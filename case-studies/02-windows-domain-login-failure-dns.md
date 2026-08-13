# Case Study 02: Windows Domain Login Failure Caused by Incorrect DHCP-Assigned DNS

**Domain:** Windows Server / Active Directory Administration  
**Severity:** High (domain authentication failure — new users could not log in on a domain-joined machine)  
**Status:** ✅ Resolved

---

## Incident Summary

A domain-joined Windows laptop suddenly stopped accepting logins from any domain account except the one that had logged in before. The previous user could still get in only because Windows fell back to cached credentials — everyone else was locked out. My first instinct was that something had broken at the Active Directory level (domain trust, replication, account issue). It turned out to be neither — the real problem was sitting one layer down, in DNS.

## Environment

- **Domain:** `company.local`
- **Client:** `CLIENT-LAPTOP` (domain-joined Windows laptop)
- **Client IP:** `192.168.10.57`
- **Gateway / DHCP server (firewall):** `192.168.10.1`
- **Domain Controller / AD DNS server:** `192.168.10.20`
- The firewall handled DHCP for the network.
- The Windows Server handled Active Directory Domain Services and DNS.

```
[ CLIENT-LAPTOP ] --- LAN --- [ Firewall / DHCP: 192.168.10.1 ]
                                        |
                                        |  (also handing out DNS = itself)
                                        v
                              [ Domain Controller / AD DNS: 192.168.10.20 ]
```

## Problem

The laptop was already joined to the domain and connected to the office network. A different domain account could not log in on it. The account previously logged into that machine still worked, since Windows was authenticating it against cached credentials rather than talking to the domain controller.

Because a domain-joined machine was rejecting a valid domain account, the initial suspicion was domain membership, domain trust, or something wrong with Active Directory authentication itself.

## Investigation

### Step 1 — Confirmed the logged-in session

```
whoami
```

This confirmed the currently active session was in fact a domain account, which meant the machine's domain trust relationship was at least partially intact — otherwise even the cached login wouldn't have worked in a way that looked "normal."

### Step 2 — Checked the network configuration

```
ipconfig /all
```

Relevant output:

```
IPv4 Address . . . . . . . . . . : 192.168.10.57
Default Gateway . . . . . . . . . : 192.168.10.1
DHCP Server  . . . . . . . . . . : 192.168.10.1
DNS Servers  . . . . . . . . . . : 192.168.10.1
```

This immediately looked wrong. The AD DNS server was `192.168.10.20`, not `192.168.10.1`. The laptop was pointed at the firewall for DNS instead of the domain controller.

### Step 3 — Checked whether Windows could locate a domain controller

```
nltest /dsgetdc:company.local
```

Result:

```
ERROR_NO_SUCH_DOMAIN
Status = 1355
```

This confirmed the client couldn't discover a domain controller at all — which lines up exactly with what happens when domain-specific DNS records (used for DC/service discovery) aren't resolvable.

### Step 4 — Tested DNS resolution against the assigned server

```
nslookup company.local
```

The DNS server configured on the client (`192.168.10.1`, the firewall) couldn't resolve the internal AD domain name. The firewall isn't authoritative for `company.local` — it has no reason to know about it.

### Step 5 — Ruled out basic connectivity

```
ping 192.168.10.20
```

The ping succeeded. So the laptop could reach the domain controller at the network level — this wasn't a routing, switch, or physical connectivity problem. That narrowed things down specifically to DNS resolution, not general connectivity.

### Step 6 — Queried the domain controller's DNS directly

```
nslookup company.local 192.168.10.20
```

This resolved successfully. That one result was the turning point — it proved AD DNS itself was healthy, and the only broken piece was *which DNS server the client had been told to use*.

### Step 7 — Verified the AD service record

```
nslookup -type=SRV _ldap._tcp.dc._msdcs.company.local 192.168.10.20
```

This returned the domain controller correctly, confirming that the SRV records AD relies on for service discovery (LDAP, Kerberos, DC location) were intact and correctly published — the problem was never inside Active Directory itself.

## Root Cause

The firewall, acting as the DHCP server, was handing out its own IP as the DNS server to domain clients:

| | Gateway | DHCP | DNS |
|---|---|---|---|
| **Before (incorrect)** | 192.168.10.1 | 192.168.10.1 | 192.168.10.1 |
| **After (correct)** | 192.168.10.1 | 192.168.10.1 | 192.168.10.20 |

A device can be the gateway and DHCP server without also being the DNS server — those are three independent roles. For a domain-joined client, DNS specifically has to point at a server that can resolve AD's zone and SRV records — in this environment, that's the domain controller, not the firewall.

There was an extra complication on top of the root cause: fixing this on the client directly (manually setting DNS) needed local administrator rights, and I didn't have a known local admin password on that laptop. Domain admin login wasn't an option either, since the machine couldn't talk to the domain properly in the first place — which was the actual problem. That created a loop:

```
Need local admin creds to fix DNS
        ↓
Domain login is failing
        ↓
Domain login needs working DNS
        ↓
Fixing DNS locally needs local admin creds
```

Rather than trying to break that loop on the client (bypassing login, pulling the machine off the domain, guessing at local admin credentials), I fixed it at the source: the DHCP configuration on the firewall. That way every client on the network got corrected automatically, not just this one laptop.

## Resolution

1. Logged into the firewall and changed the DHCP scope's DNS option from `192.168.10.1` to `192.168.10.20`, leaving the gateway unchanged at `192.168.10.1`.
2. Released and renewed the lease on the affected laptop:

```
ipconfig /release
ipconfig /renew
```

3. Re-checked the configuration:

```
ipconfig /all
```

The client now showed `192.168.10.20` as its DNS server, with the gateway still correctly at `192.168.10.1`.

## Validation

```
nslookup company.local
nltest /dsgetdc:company.local
nltest /sc_verify:company.local
```

All three came back clean — DNS resolved the domain, the domain controller was discoverable, and the secure channel to the domain verified successfully. I then tested login with a different domain account on the same laptop, and it authenticated normally.

## Impact

- Restored domain authentication for all accounts on the affected device, not just cached ones.
- Fixed the issue centrally at the DHCP level, so any other client that had picked up the same bad DNS setting was corrected without needing individual visits.
- Avoided any workaround that would have weakened security (no local admin bypass, no removing the machine from the domain).

## Lessons Learned

- Active Directory depends heavily on DNS — specifically the SRV records used for locating domain controllers, LDAP, and Kerberos. A client can have a valid IP, internet access, and successful pings to the DC and still fail domain authentication if DNS is wrong.
- Cached credentials can mask a DNS problem. The previous user logging in fine gave a false sense that "the domain is working" — it wasn't; Windows was just avoiding the domain controller entirely for that session.
- DHCP, gateway, and DNS are three separate roles that happen to often sit on the same device (like a firewall/router) — but for domain clients, DNS specifically needs to point at whatever server is authoritative for the AD zone.
- When a fix requires local admin rights you don't have, check whether the same problem can be corrected centrally (DHCP, GPO, DNS server) instead of trying to work around the missing credentials on the endpoint.
- `nltest /dsgetdc` and `nslookup <domain> <dc-ip>` (querying the DC's DNS directly) are quick ways to tell whether the problem is Active Directory itself or just what DNS server the client happens to be using.

## Final Takeaway

When a domain-joined machine can't authenticate, don't jump straight to "AD is broken." Check DNS first — specifically, check *which* DNS server the client is actually using, not just whether DNS in general is reachable. In this case, everything downstream of DNS (the domain controller, the SRV records, AD itself) was completely healthy the whole time.
