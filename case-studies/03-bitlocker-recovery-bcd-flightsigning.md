# IT Incident: Unexpected BitLocker Recovery Triggered by a BCD Change

## Incident Overview

A domain-joined Windows workstation unexpectedly requested a BitLocker recovery key during startup. The recovery password was not available in the organization's Active Directory search.

Rather than reinstalling Windows, I investigated the recovery trigger and attempted to restore the affected boot configuration while preserving the encrypted data.

## Environment

- Windows 10 workstation (as identified by its boot entry)
- Windows Server 2022 Active Directory Domain Services
- BitLocker Drive Encryption
- UEFI boot
- Windows Recovery Environment (WinRE)

## Symptoms

- The workstation entered BitLocker recovery during startup.
- The recovery screen requested a 48-digit recovery password.
- The reported BCD setting was `0x1600007e`.
- The affected boot application was `\Windows\System32\winload.efi`.

<!-- <img width="1599" height="899" alt="image" src="https://github.com/user-attachments/assets/efc9bf23-f135-46f9-9293-7b0bfa949530" /> -->
![BitLocker Recovery Screen](../assets/bitlocker-screen.webp) 


## Investigation and Troubleshooting

### 1. Checked Active Directory for the recovery password

On the Domain Controller, I opened **Server Manager → Manage → Add Roles and Features → Features → Remote Server Administration Tools → Feature Administration Tools → BitLocker Drive Encryption Administration Utilities** and installed **BitLocker Recovery Password Viewer**.

After installation, I reopened Active Directory Users and Computers:

```cmd
dsa.msc
```

I located the affected computer object and opened **Properties → BitLocker Recovery**.

**Observation:** No recovery passwords were displayed for the computer object. I then right-clicked the domain, selected **Find BitLocker Recovery Password**, and searched with the first eight characters of the recovery key ID. This search also returned no matching key.

The viewer retrieves previously backed-up recovery information; installing it does not generate a recovery password for an already encrypted drive. The absence of a visible key does not establish that none exists in another authorized storage location.

### 2. Identified the BitLocker recovery trigger

I examined the recovery screen before making any changes. It reported that a BCD setting had changed for the Windows boot application.

| Field | Observed value |
| --- | --- |
| BCD setting | `0x1600007e` |
| Boot application | `\Windows\System32\winload.efi` |
| Affected volume | Windows OS volume |

I investigated the BCD configuration rather than clearing the TPM or modifying unrelated firmware settings.

### 3. Accessed WinRE and inspected boot configuration

From the BitLocker recovery screen, I selected **Skip this drive → Troubleshoot → Advanced options → Command Prompt**.

I ran the following read-only command:

```cmd
bcdedit /enum all
```

The output contained these relevant findings (excerpt, with device-specific information omitted):

```text
Windows Boot Manager
identifier              {bootmgr}
flightsigning           Yes

Windows Boot Loader
identifier              {default}
description             Windows 10
flightsigning           Yes

Windows Boot Loader
identifier              {current}
description             Windows Recovery Environment
winpe                   Yes
```

<!-- ![Original WinRE diagnostic output identifying the active recovery environment](assets/winre-bcd-diagnostics.webp) -->
<!-- <img width="899" height="1599" alt="image-1" src="https://github.com/user-attachments/assets/120ca3e9-64bf-4f34-a549-924bcb02acf6" />
<img width="899" height="1599" alt="image" src="https://github.com/user-attachments/assets/ae3dbcae-2d1f-4c2f-93b4-a1cf241af9e7" />
<img width="899" height="1599" alt="image" src="https://github.com/user-attachments/assets/faf65630-68b1-4210-91a1-3014a72bac7f" /> -->

![Troubleshooting Step 1](../assets/Image-1.webp)

![Troubleshooting Step 2](../assets/Image-2.webp)

![Troubleshooting Step 3](../assets/Image-3.webp)



The screenshot shows the WinRE boot entry. In the preceding portion of the same diagnostic output, flight signing was enabled in both the installed OS loader and boot manager. This setting concerns the trust of flight-signed Windows builds.

An important distinction was that `{current}` referred to WinRE, whereas `{default}` referred to the installed Windows OS.

### 4. Restored the affected BCD settings

The recovery message and diagnostic output pointed to an unexpected flight-signing configuration. For this production workstation, I attempted to restore the default configuration by removing the explicit flight-signing setting from the relevant entries.

```cmd
bcdedit /deletevalue {default} flightsigning
bcdedit /deletevalue {bootmgr} flightsigning
```

Both commands returned:

```text
The operation completed successfully.
```

These commands modify the boot configuration; they do not decrypt a locked volume or disable BitLocker.

> This was a targeted remediation based on the observed recovery error, not a general-purpose BitLocker recovery method. The original BCD baseline was not independently available, and a boot configuration change can cause startup problems. Back up the BCD and important data where possible before applying such changes.

### 5. Verified the remediation

I re-enumerated both boot entries:

```cmd
bcdedit /enum {default}
bcdedit /enum {bootmgr}
```

**Observation:** The `flightsigning` entry was no longer present in either boot entry.

![Original command output showing both successful changes and subsequent verification](../assets/bitlocker-screen.webp)
<!-- <img width="899" height="1599" alt="image" src="https://github.com/user-attachments/assets/8449541d-10e8-42ea-841e-ca4eee24b401" /> -->
<!-- ![BCD Repair Verification](assets/bcd-repair-verification.webp) -->

### 6. Perform a normal boot test

The next step was to perform a clean shutdown from WinRE:

```cmd
wpeutil shutdown
```

After powering the machine back on, the validation criteria were normal startup without another recovery prompt, access to the original files, and confirmation that BitLocker protection remained enabled.

## Root Cause Analysis

The most likely recovery trigger was an unexpected change to the BCD flight-signing configuration. BitLocker monitors security-sensitive boot settings, and a change can cause TPM-based automatic unlocking to fail.

The cause of the underlying configuration change (such as a Windows update or another modification) was not independently established.

## Outcome

- Active Directory recovery password lookup: no match found.
- BCD flight-signing configuration: removed from both affected entries and verified.
- Windows reinstallation or formatting: not performed during the documented troubleshooting.
- Post-restart Windows boot, data access and BitLocker protection: **pending final confirmation**.

## Preventive Actions

- Configure Group Policy to back up BitLocker recovery information to AD DS before enabling encryption.
- Verify recovery password availability and restrict access to authorized administrators.
- Maintain endpoint backups and monitor unexpected boot configuration changes.
- Suspend and resume BitLocker for approved firmware maintenance when required.
- After recovery, determine what caused the configuration change and verify BitLocker protection status.

## Skills Demonstrated

- Active Directory administration
- BitLocker recovery management
- Windows Recovery Environment troubleshooting
- BCD analysis and targeted remediation
- Incident investigation and data preservation
- Root cause analysis and preventive security controls

## References

- [Microsoft Learn — Boot Configuration Data settings and BitLocker](https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/bcd-settings-and-bitlocker)
- [Microsoft Learn — BitLocker recovery process](https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/recovery-process)
- [Microsoft Learn — BCDEdit /deletevalue](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/bcdedit--deletevalue)

---

Organization-specific hostnames, domain names, recovery key IDs and disk serial numbers have been omitted. Screenshots are original diagnostic evidence; device-specific boot entry identifiers may remain visible.
