# How I Fixed a Windows PC That Became Slow and Froze After User Login

## 1. About the Issue

Recently, I worked on a Windows PC in our office that had a strange problem.

A domain user could log in without any issue, and the desktop loaded normally. However, after a few seconds, the PC started getting slow. Applications stopped responding, and eventually the entire computer froze.

When I logged in using the local administrator account, the PC worked normally. But if the affected user was already logged in and I switched back to the administrator account, the PC would also freeze.

At times, even the keyboard and mouse stopped responding, so I had to force-restart the computer.

**The issue was not with user login. It was with the system becoming slow and freezing after login.**

My goal was to fix the issue without formatting the PC, deleting the user profile, removing applications, or rejoining the domain.

## 2. Environment

| Item | Details |
| --- | --- |
| Operating system | Windows 10 |
| Setup | Active Directory domain-joined PC |
| Affected account | Domain user |
| Troubleshooting account | Local administrator |
| Status | Working normally during the final test |

Company and user details have been hidden for privacy.

## 3. My Troubleshooting Process

![Troubleshooting Workflow](./assets/windows-post-login-troubleshooting-flowchart.png)
    
### Step 1: Check Application Logs

Since the administrator account was working normally, I used it to check the Windows Application logs.

I ran this PowerShell command:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName   = 'Application'
    ID        = 1000, 1001, 1002
    StartTime = (Get-Date).AddDays(-2)
} -ErrorAction SilentlyContinue |
Select-Object TimeCreated, Id, ProviderName, Message |
Format-List
```

I found errors related to Windows Search, Microsoft Copilot and some application installation failures.

These errors gave me a few clues, but they did not prove which process was causing the freeze.

### Step 2: Check the User Profile

Next, I checked whether the user's Windows profile was loading correctly.

```powershell
Get-WinEvent -FilterHashtable @{
    LogName   = 'Microsoft-Windows-User Profile Service/Operational'
    StartTime = (Get-Date).AddHours(-12)
} -ErrorAction SilentlyContinue |
Select-Object TimeCreated, Id, LevelDisplayName, Message |
Format-List
```

The logs showed that:

- The user profile loaded successfully.
- The user's registry files, such as `NTUSER.DAT` and `UsrClass.dat`, loaded normally.
- The login process completed.
- There were no profile-loading errors in the logs I checked.

Based on this, I decided not to delete or recreate the user profile at this stage.

### Step 3: Check System Logs and Network Settings

I checked the System event logs for errors around the time the PC was freezing.

```powershell
Get-WinEvent -FilterHashtable @{
    LogName   = 'System'
    StartTime = (Get-Date).AddHours(-2)
    Level     = 1, 2, 3
} -ErrorAction SilentlyContinue |
Select-Object TimeCreated, Id, ProviderName, Message |
Format-List
```

| Event ID | What I found |
| --- | --- |
| 8016 | DNS registration failed |
| 5719 | The PC could not contact the domain controller |
| 1129 | Group Policy could not be applied because of a network issue |
| 10400 | The Ethernet driver requested a reset |
| 10010 | Windows Search did not respond within the expected time |
| 41 / 6008 | The PC was shut down unexpectedly |

I also found a manually configured DNS setting and corrected it. This resolved the DNS issue.

However, I did not assume DNS was the reason for the complete system freeze. It could have been a separate issue. The Ethernet driver reset was another clue, not a confirmed cause.

### Step 4: Check Scheduled Tasks

I checked whether any scheduled task started around the time the user logged in.

```powershell
# Set these values to the relevant incident window.
$start = (Get-Date).AddMinutes(-30)
$end = Get-Date

Get-WinEvent -FilterHashtable @{
    LogName   = 'Microsoft-Windows-TaskScheduler/Operational'
    StartTime = $start
    EndTime   = $end
} -ErrorAction SilentlyContinue |
Select-Object TimeCreated, Id, Message |
Format-List
```

I found that several antivirus-related scheduled tasks were registered again when the user signed in.

Their result code was `267011` (`0x00041303`), which means the currently registered tasks had not yet run.

This meant I could not blame those scheduled scans for the freeze just because they appeared in the logs.

I kept endpoint protection enabled throughout the troubleshooting.

### Step 5: Check Windows Prefetch

At this point, I wanted to know which applications had been running around the time of the freeze.

Process Creation Auditing was not enabled before the incident, so I could not use the old Security logs to find the process names.

Instead, I checked the Windows Prefetch folder.

```powershell
# Replace with the incident's relevant start and end times.
$start = (Get-Date).AddHours(-2)
$end = Get-Date

Get-ChildItem 'C:\Windows\Prefetch' -Filter '*.pf' |
Where-Object {
    $_.LastWriteTime -ge $start -and
    $_.LastWriteTime -le $end
} |
Sort-Object LastWriteTime |
Select-Object LastWriteTime, Name
```

Some of the process names I found were:

| Process | Application |
| --- | --- |
| `UPDATE.EXE` and `TEAMS.EXE` | Possible Microsoft Teams activity |
| `E_YATIVXE.EXE` | Epson Status Monitor |
| `KSOMISC.EXE` | Kingsoft / WPS Office component |
| `PROMECEFPLUGINHOST.EXE` | WPS Office plugin component |
| `SEARCHAPP.EXE` | Windows Search |
| `COPILOTAPP.EXE` | Microsoft Copilot |
| `MSEDGEWEBVIEW2.EXE` | Microsoft Edge WebView2 |

I initially suspected WPS Office because one of its process names was similar to the unfamiliar process I had noticed earlier.

However, I could not find a matching WPS Office installation or startup entry. I also could not copy the original Prefetch files for further analysis.

Prefetch gave me useful clues, but it did not prove which application caused the freeze.

### Step 6: Check Startup Applications Using Autoruns

I used Microsoft Sysinternals Autoruns to check the affected user's startup entries from the local administrator account.

I selected the affected user and checked the Logon, Explorer and Scheduled Tasks tabs. I also reviewed the saved Autoruns report.

I found five startup entries under the user's registry Run key:

```text
HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run
```

| Startup entry | Executable |
| --- | --- |
| Microsoft Teams Classic | `Update.exe` |
| Epson Status Monitor — entry 1 | `E_YATIVXE.EXE` |
| Epson Status Monitor — entry 2 | `E_YATIVXE.EXE` |
| Microsoft Edge AutoLaunch | `msedge.exe` |
| OneDrive | `OneDrive.exe` |

I also found a OneDrive scheduled startup task linked to the affected user.

These entries were worth testing because some of the same process names appeared in the earlier Prefetch results. The reported publishers were verified, but that does not mean an application cannot cause performance problems.

## 4. How I Fixed the Issue

I decided to stop these applications from starting automatically. I did not uninstall them.

### Step 7: Back Up the Registry and Remove the Startup Entries

Initially, I tried to disable the entries using Autoruns, but some of them failed to disable.

I then checked the affected user's registry from the administrator account. All five startup values were still present.

Before removing anything, I created a registry backup. The first backup attempt failed, so I saved it in a different folder, which worked.

The following is a sanitized example of the PowerShell script used during troubleshooting. Replace the placeholders with the correct user SID and verified registry value names. Do not run it against a different user's registry.

```powershell
# Run from an elevated PowerShell session.
# Replace with the verified SID of the affected user.
$sid = '<AFFECTED_USER_SID>'
$key = "HKU\$sid\Software\Microsoft\Windows\CurrentVersion\Run"

# The target hive must already be loaded; do not modify a different user's hive.
reg.exe query $key
if ($LASTEXITCODE -ne 0) {
    throw 'Target Run key is unavailable. Verify the correct user hive first.'
}

$backupDir = 'C:\IT-Troubleshooting'
New-Item -ItemType Directory -Path $backupDir -Force -ErrorAction Stop | Out-Null

$backup = Join-Path $backupDir (
    'User_Startup_Backup_{0}.reg' -f (Get-Date -Format 'yyyyMMdd_HHmmss')
)

reg.exe export $key $backup /y
if ($LASTEXITCODE -ne 0 -or -not (Test-Path -LiteralPath $backup)) {
    throw 'Registry backup failed. No startup entries will be removed.'
}

# Review registry output and replace each placeholder with the exact
# value name verified on the workstation. Never delete the entire Run key.
$entries = @(
    'com.squirrel.Teams.Teams',
    'OneDrive',
    '<VERIFIED_EPSON_RUN_VALUE_1>',
    '<VERIFIED_EPSON_RUN_VALUE_2>',
    '<VERIFIED_EDGE_AUTOLAUNCH_RUN_VALUE>'
)

if ($entries -match '<.*>') {
    throw 'Replace all placeholders with verified registry value names.'
}

foreach ($entry in $entries) {
    reg.exe delete $key /v $entry /f
    if ($LASTEXITCODE -ne 0) {
        Write-Warning "Could not remove startup value: $entry"
    }
}

reg.exe query $key
```

After running the script, I confirmed that:

- The registry backup was saved successfully.
- All five selected startup entries were removed.
- No application was uninstalled.
- The user's profile and files were kept.

### Step 8: Disable the OneDrive Startup Task

Since OneDrive also had a scheduled task for this user, I disabled only that user's task.

```powershell
$sid = '<AFFECTED_USER_SID>'
$taskName = "OneDrive Startup Task-$sid"

Get-ScheduledTask -TaskName $taskName

# Execute only after verifying that the matching task belongs to this user.
Disable-ScheduledTask -TaskName $taskName

Get-ScheduledTask -TaskName $taskName |
Select-Object TaskName, State
```

The task status changed to `Disabled`.

This could stop OneDrive from syncing automatically after login, so its startup should be restored later if the user needs it.

### Step 9: Enable Process Creation Auditing

Before testing again, I enabled Process Creation Auditing. This would help me check the processes started during the next login if the issue happened again.

```cmd
auditpol /get /subcategory:"Process Creation"
auditpol /set /subcategory:"Process Creation" /success:enable
auditpol /get /subcategory:"Process Creation"
```

The final result showed:

```text
Process Creation    Success
```

New process creation events could now be recorded under Security Event ID 4688.

This does not recover old process logs. In a company environment, audit settings should follow the organization's security policy.

## 5. Testing the Result

I checked that the remote support service was running in automatic mode and confirmed that the affected user was signed out.

I then signed in to the affected user's account again.

This time, the desktop loaded normally and the PC did not become slow or freeze during the test.

I also checked the running processes:

```cmd
tasklist
```

| Check | Result |
| --- | --- |
| User login | Successful |
| PC performance after login | Normal during the test |
| Teams and Epson Status Monitor | Not running in the process list |
| OneDrive | Not running in the process list |
| WPS-related processes | Not running in the process list |
| Windows Search and Phone Link | Running normally while the PC was responsive |
| Antivirus and remote support | Still running |

I did not need to format Windows, recreate the profile or rejoin the domain.

The process list was only a snapshot of the running applications at that time; it was not a full CPU, memory or disk usage report.

## 6. What Caused the Issue?

Based on the findings, I believe one or more user-specific startup applications may have been causing the PC to slow down and freeze after login.

Microsoft Teams Classic and Epson Status Monitor were the main suspects because I found their startup entries and related process names in the earlier investigation.

However, I disabled multiple startup applications together and also corrected the DNS settings during troubleshooting. Therefore, I cannot say for certain which single process caused the problem.

**The PC worked normally after the changes, but the exact root cause was not confirmed.**

There was also no evidence that proved this was a malware incident.

## 7. Rollback and Next Steps

If any of the removed startup applications are needed again, the original entries can be restored from the registry backup. The correct user registry must be loaded before restoring the backup.

```powershell
# Use the exact backup created during remediation.
reg.exe import '<VERIFIED_REGISTRY_BACKUP_PATH>'

# If OneDrive startup is required, re-enable the verified user-specific task.
Enable-ScheduledTask -TaskName 'OneDrive Startup Task-<AFFECTED_USER_SID>'
```

I would not restore all the startup entries together if I wanted to identify the exact cause. I would restore one required entry at a time and test the PC.

Other follow-up checks include:

- Monitor the PC during normal use.
- Check Office, Outlook, printing and any required OneDrive synchronization.
- If the issue comes back, review Event ID 4688 and check CPU, memory and disk usage.
- Investigate the Ethernet driver if network resets continue.
- Follow the company's policy for process auditing.

Long-term testing and testing each startup application separately were not completed at the time of writing.

## 8. What I Learned

- A user can log in successfully even if an application causes problems after login.
- Windows Event Logs and Prefetch are useful for finding clues.
- Autoruns can show startup entries that are not easy to find in Task Manager.
- Taking a backup before changing the registry is important.
- It is better to investigate startup applications before deleting a user profile or formatting a PC.
- Fixing an issue does not always mean the exact root cause has been confirmed.

## Skills Used

- Windows troubleshooting
- Active Directory and DNS troubleshooting
- Windows Event Log analysis
- Prefetch analysis
- Microsoft Sysinternals Autoruns
- Registry backup and recovery
- Scheduled Task troubleshooting
- Process Creation Auditing
- Remote IT support

## References

- [Microsoft Sysinternals Autoruns](https://learn.microsoft.com/en-us/sysinternals/downloads/autoruns)
- [Troubleshoot user profiles with events](https://learn.microsoft.com/en-us/troubleshoot/windows-server/user-profiles-and-logon/troubleshoot-user-profiles-events)
- [Windows Security Event 4688](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4688)
- [Task Scheduler error and success constants](https://learn.microsoft.com/en-us/windows/win32/taskschd/task-scheduler-error-and-success-constants)
- [Microsoft DNS client settings recommendations](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/best-practices-for-dns-client-settings)

---

*This case study is based on a real IT support incident. Company names, employee names, computer names, IP addresses, domain names, user SIDs and internal paths have been removed or replaced with placeholders. Original corporate logs and Autoruns files are not included.*
