# Windows Lab Dropper

<p align="center">
  <img src="./assets/lab-dropper-banner.svg" alt="Windows Lab Dropper - Isolated research environment" width="760">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Windows-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="Windows">
  <img src="https://img.shields.io/badge/Environment-Isolated_Lab-red?style=for-the-badge&logo=virtualbox&logoColor=white" alt="Isolated Lab">
  <img src="https://img.shields.io/badge/Privilege-Administrator-orange?style=for-the-badge&logo=windowsterminal&logoColor=white" alt="Administrator">
</p>

> [!CAUTION]
> **This is an intentionally intrusive lab script.** It disables Microsoft Defender protections and the Windows Firewall, downloads an executable over HTTP, creates logon persistence, opens inbound TCP/4444, and launches the downloaded payload.
>
> Run **only** in an expendable, isolated VM with no access to production networks or sensitive data. Do not run on a personal, managed, or corporate system.

---

## Mission

`dropper.bat` is a Windows endpoint exercise for studying the deployment and detection of a simple dropper in a controlled environment. Its hard-coded lab server is:

```text
http://192.168.56.101:8000/lab_payload.exe
```

The payload is **not included** in this repository. The download destination and runtime name are:

```text
%ProgramData%\Microsoft\Windows\WER\Temp\svc.exe
```

## Execution Pipeline

```mermaid
flowchart LR
  A[Launch .bat] --> B[Self-elevate]
  B --> C[Disable Defender]
  C --> D[Silence notifications]
  D --> E[Disable firewall]
  E --> F[Download payload]
  F --> G[Create logon task]
  G --> H[Launch svc.exe]
  H --> I[Verify process and port]
```

| Phase | Script action | Observable result |
|:--|:--|:--|
| 0 | Requests administrator elevation | Hidden elevated PowerShell process |
| 1 | Disables Defender monitoring via PowerShell and registry policy | Real-time protection may switch to OFF |
| 2 | Suppresses Defender notifications and Windows notification service | Fewer endpoint alerts |
| 3 | Disables all firewall profiles and adds inbound TCP/4444 rule | Firewall state changed; rule `L_4444` created |
| 4 | Downloads the lab payload with up to five WebClient/curl attempts | `svc.exe` is placed in `WER\Temp` |
| 5 | Creates/deletes and recreates a single logon scheduled task | Task named `\Microsoft\Windows\WindowsUpdate\AU` |
| 6 | Starts `svc.exe` if it is not already running | Payload process appears |
| 7 | Rechecks the process and network listener | Results appended to the log |

## Operating Safely

Before launch, prepare the VM as a disposable lab:

- Use a host-only or isolated virtual network.
- Remove credentials and sensitive shares.
- Confirm Tamper Protection can be disabled for the exercise.
- Snapshot the VM so it can be restored quickly.
- Keep the HTTP payload server inside the lab network.
- Monitor process, registry, task, firewall, and network changes.
- Do not expose TCP/4444 beyond the lab VM.

The script expects Microsoft Defender Tamper Protection to be disabled manually. If Defender remains ON, the script records this condition and exits before downloading.

## Run and Observe

From an authorized Windows lab VM:

```bat
dropper.bat
```

The elevated copy runs hidden. Observe activity through these locations:

| Artifact | Location |
|:--|:--|
| Execution log | `%ProgramData%\Microsoft\Windows\WER\Temp\dropper.log` |
| Downloaded payload | `%ProgramData%\Microsoft\Windows\WER\Temp\svc.exe` |
| Persistence | Task Scheduler: `\Microsoft\Windows\WindowsUpdate\AU` |
| Firewall rule | `L_4444`, inbound TCP/4444 |

Useful observation commands:

```bat
type "%ProgramData%\Microsoft\Windows\WER\Temp\dropper.log"
schtasks /query /tn "\Microsoft\Windows\WindowsUpdate\AU" /v /fo LIST
tasklist /fi "imagename eq svc.exe"
netstat -ano | findstr 4444
```

## Restore the Lab VM

> [!IMPORTANT]
> Reverting the VM snapshot is the safest cleanup. If a snapshot is unavailable, run the following manual cleanup from an elevated Command Prompt.

```bat
schtasks /delete /tn "\Microsoft\Windows\WindowsUpdate\AU" /f
taskkill /f /im svc.exe
netsh advfirewall firewall delete rule name="L_4444"
netsh advfirewall set allprofiles state on

reg delete "HKLM\SOFTWARE\Policies\Microsoft\Windows Defender" /f
reg delete "HKLM\Software\Policies\Microsoft\Windows Defender\UX Configuration" /f
reg delete "HKLM\SOFTWARE\Policies\Microsoft\Windows Defender Security Center\Systray" /f
gpupdate /force

del /f /q "%ProgramData%\Microsoft\Windows\WER\Temp\svc.exe"
del /f /q "%ProgramData%\Microsoft\Windows\WER\Temp\dropper.log"
```

Finally, verify and re-enable Defender through Windows Security if required. Revert or reboot the disposable VM before using it again.

## Troubleshooting

| Log/result | Meaning | Response |
|:--|:--|:--|
| `Defender still ON - Tamper Protection likely ON` | Defender could not be changed | Turn off Tamper Protection in Windows Security, then retry inside the lab |
| `Download failed` | HTTP server, routing, or filename-size validation failed | Verify the payload server and confirm the file is larger than 10,000 bytes |
| `Schtask failed` | Scheduled task creation was rejected | Open Task Scheduler and review elevation, task path, and policy events |
| `svc.exe died - Defender killed it` | Payload started, then was removed or terminated | Review Defender/endpoint telemetry and payload signing |
| `svc.exe already running` | A prior process instance was detected | Stop and clean it before the next test |

## Detection Notes

Useful defenders and analysts can correlate:

- Administrator elevation followed by Defender preference changes
- New or modified Defender policy registry keys
- Firewall profile changes and creation of `L_4444`
- A Windows Defender notification service stop
- Downloads from private HTTP addresses to `WER\Temp`
- Creation of a task under `\Microsoft\Windows\WindowsUpdate\AU`
- Execution of an unsigned executable named `svc.exe`
- Inbound listener activity on TCP/4444

## Repository Contents

```text
.
+-- dropper.bat
+-- README.md
+-- assets/
    +-- lab-dropper-banner.svg
```
