# IT Incident Case Studies

A collection of real IT/sysadmin issues I've run into on the job — how I figured out the root cause and how I fixed them.

Each case study follows the same format: **Problem → Environment → Investigation → Root Cause → Resolution → Tools Used → Key Learnings**, so it's easy to skim or read in full.

## Why this repo exists

Most portfolios only show finished projects. This one shows the actual troubleshooting process — the steps I took, the tools I used, and the wrong turns before finding the real cause. That's usually the part that doesn't get shown, but it's the part that actually matters in real IT work.

## Case Studies

| # | Title | Domain | Key Tools |
|---|-------|--------|-----------|
| 01 | [Cross-Domain Email Forwarding Failure (M365 → Google Workspace)](case-studies/01-cross-domain-email-forwarding-m365.md) | Exchange Online / Email Routing | Microsoft 365 Defender, Exchange Admin Center, Message Trace, MXToolbox |
| 02 | [Windows Domain Login Failure Caused by Incorrect DHCP-Assigned DNS](case-studies/02-windows-domain-login-failure-dns.md) | Windows Server / Active Directory | `ipconfig`, `nslookup`, `tracert`, DHCP/DNS configuration |
| 03 | [Unexpected BitLocker Recovery Triggered by a BCD Configuration Change](case-studies/03-bitlocker-recovery-bcd-flightsigning.md) | Windows Security / Endpoint Encryption | BitLocker Recovery Password Viewer, AD DS, WinRE, `bcdedit` |
| 04 | [How I Fixed a Windows PC That Became Slow and Froze After User Login](case-studies/windows-post-login-performance-degradation-and-freeze.md) | Windows Troubleshooting / System Performance | Event Viewer, PowerShell, Prefetch, Sysinternals Autoruns, Windows Registry, Process Creation Auditing |

*(More will be added as I solve new issues.)*

## About

Maintained by Parmeshwar Kanhere — IT Executive @ Astec Valves & fittings pvt ltd .

Connect: [LinkedIn](https://www.linkedin.com/in/parmeshwar-kanhere/) | [Portfolio](https://parmeshwar-kanhere-qj0pxls.gamma.site/)
