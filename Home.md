The MITRE ATT&CK Matrix™ is a categorized overview of attacker tactics and techniques.  You can learn more about the ATT&CK model at  [https://attack.mitre.org/wiki/Main_Page](https://attack.mitre.org/wiki/Main_Page). It visually aligns individual techniques under the tactics in which they can be applied. Some techniques span more than one tactic because they can be used for different purposes.  

At Veramine we found this matrix to be a helpful way for defenders to think about defense and coverage of visibility.  This wiki makes an effort to describe Veramine's detection and response capabilities in the context of the ATT&CK matrix.


| Persistence |  Privilege Escalation | Defense Evasion | Credential Access | Discovery | Lateral Movement | Execution | Collection | Exfiltration | Command and Control |
|-------------|-----------------------|-----------------|-------------------|-----------|------------------|-----------|----------------|--------------|---------------------|
| [[Accessibility Features|Accessibility-Features]] &#x2705; | [[Accessibility Features|Accessibility-Features]] &#x2705; | Binary Padding | Brute Force | Discovery 1 | Lateral Movement 1 | Execution 1 | Collection 1 | Exfiltration 1 | Command and Control 1 |
| [[AppInit DLLs|AppInit-DLLs]] &#x2705; | [[AppInit DLLs|AppInit-DLLs]] &#x2705; | Bypass User Account Control | Credential Dumping | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| Authentication Package | Bypass User Account Control | Code Signing | Credential Manipulation | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| Basic Input/Output System ❌ | DLL Injection | Component Firmware | Credentials in Files | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| Bootkit ❌ | DLL Search Order Hijacking | Component Object Model Hijacking | Exploitation of Vulnerability | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| Change Default File Association | Exploitation of Vulnerability | DLL Injection | Input Capture | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| Component Firmware ❌ | [[File System Permissions Weakness|File-System-Permissions-Weakness]] &#x2705; | DLL Search Order Hijacking | Network Sniffing | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| Component Object Model Hijacking | Legitimate Credentials | [[DLL Side-Loading|DLL-Side-Loading]] &#x2705; | Two-Factor Authentication Interception | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| [[DLL Search Order Hijacking|DLL-Side-Loading]] &#x2705; | Local Port Monitor | Disabling Security Tools |   | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| External Remote Services ❌ | [[New Service|New-Service]] &#x2705; | Exploitation of Vulnerability |   | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| [[File System Permissions Weakness|File-System-Permissions-Weakness]] &#x2705; | Path Interception | File Deletion |   | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| Hypervisor ❌ | Scheduled Task ❌ | File System Logical Offsets |   | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| [[Icon Overlay Handler|Icon-Overlay-Handler]] &#x2705; | Service Registry Permissions Weakness | Indicator Blocking |   | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| Legitimate Credentials | Web Shell | Indicator Removal from Tools |   | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| [[Local Port Monitor|Local-Port-Monitor]] &#x2705; | | Indicator Removal on Host |   | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| [[Logon Scripts|Logon-Scripts]] &#x2705; |  | Install Root Certificate |   | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| Modify Existing Service |  | InstallUtil |   | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| [[Netsh Helper DLL|Netsh-Helper-DLL]] &#x2705; |  | Legitimate Credentials |   | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| [[New Service|New-Service]] &#x2705; |  | MSBuild |   | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| Path Interception |  | Masquerading |   | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| Redundant Access |  | Modify Registry |   | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| [[Registry Run Keys / Start Folder|Registry-Run-Key]] &#x2705; |  | NTFS Extended Attributes |   | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| Scheduled Task ❌ |  | Network Share Connection Removal |   | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| [[Security Support Provider|Security-Support-Provider]] &#x2705; |  | Obfuscated Files or Information |   | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| Service Registry Permissions Weakness |  | Process Hollowing |   | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| Shortcut Modification ❌ |  | Redundant Access |   | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| Web Shell ❌ |  | Regsvcs/Regasm |   | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| Windows Management Instrumentation Event Subscription ❌ | | Regsvr32 |   | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| [[Winlogon Helper DLL|Winlogon-Helper-DLL]] &#x2705; | | Rootkit |   | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
|  | | Rundll32 |   | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
|  | | Scripting |   | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
|  | | Software Packing |   | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
|  | | Timestomp |   | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
