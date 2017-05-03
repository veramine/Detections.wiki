The MITRE ATT&CK Matrix™ is a categorized overview of attacker tactics and techniques.  You can learn more about the ATT&CK model at  [https://attack.mitre.org/wiki/Main_Page](https://attack.mitre.org/wiki/Main_Page). It visually aligns individual techniques under the tactics in which they can be applied. Some techniques span more than one tactic because they can be used for different purposes.  

At Veramine we found this matrix to be a helpful way for defenders to think about defense and coverage of visibility.  This wiki makes an effort to describe Veramine's detection and response capabilities in the context of the ATT&CK matrix.  We have started by populating the first four topics (Persistence, Privilege Escalation, Defense Evasion, and Credential Access) and plan to add the other six categories in the future. 


| Persistence |  Privilege Escalation | Defense Evasion | Credential Access | 
|-------------|-----------------------|-----------------|-------------------|
| [[Accessibility Features|Accessibility-Features]] &#x2705; | [[Accessibility Features|Accessibility-Features]] &#x2705; | [[Binary Padding|Binary-Padding]] &#x2705; | Brute Force | 
| [[AppInit DLLs|AppInit-DLLs]] &#x2705; | [[AppInit DLLs|AppInit-DLLs]] &#x2705; | [[Bypass User Account Control|Bypass-User-Account-Control]] &#x2705; | Credential Dumping | 
| [[Authentication Package|LSA-Packages]] &#x2705; | [[Bypass User Account Control|Bypass-User-Account-Control]] &#x2705; | [[Code Signing|Code-Signing]] &#x2705; | Credential Manipulation | 
| Basic Input/Output System ❌ | [[DLL Injection|DLL-Injection]] &#x2705; | Component Firmware ❌ | Credentials in Files | 
| Bootkit ❌ | [[DLL Search Order Hijacking|DLL-Side-Loading]] &#x2705; | [[Component Object Model Hijacking|Component-Object-Model-Hijacking]] &#x2705; | [[Exploitation of Vulnerability|Exploitation-of-Vulnerability]] &#x2705; | 
| [[Change Default File Association|Change-Default-File-Association]] &#x2705; | [[Exploitation of Vulnerability|Exploitation-of-Vulnerability]] &#x2705; | [[DLL Injection|DLL-Injection]] &#x2705; | Input Capture | 
| Component Firmware ❌ | [[File System Permissions Weakness|File-System-Permissions-Weakness]] &#x2705; | [[DLL Search Order Hijacking|DLL-Side-Loading]] &#x2705; | Network Sniffing | 
| [[Component Object Model Hijacking|Component-Object-Model-Hijacking]] &#x2705; | Legitimate Credentials ❌ | [[DLL Side-Loading|DLL-Side-Loading]] &#x2705; | Two-Factor Authentication Interception | 
| [[DLL Search Order Hijacking|DLL-Side-Loading]] &#x2705; | [[Local Port Monitor|Local-Port-Monitor]] &#x2705; | [[Disabling Security Tools|Disabling-Security-Tools]] &#x2705; |   | 
| External Remote Services ❌ | [[New Service|New-Service]] &#x2705; | [[Exploitation of Vulnerability|Exploitation-of-Vulnerability]] &#x2705; |   | 
| [[File System Permissions Weakness|File-System-Permissions-Weakness]] &#x2705; | Path Interception ❌ | [[File Deletion|File-Deletion]] &#x2705; |   | 
| Hypervisor ❌ | Scheduled Task ❌ | File System Logical Offsets ❌ |   | 
| Legitimate Credentials ❌ | [[Service Registry Permissions Weakness|Service-Registry-Permissions-Weakness]]  &#x2705; | [[Indicator Blocking|Indicator-Blocking]] &#x2705; |   | 
| [[Local Port Monitor|Local-Port-Monitor]] &#x2705; | Web Shell ❌ | [[Indicator Removal from Tools|Indicator-Removal-from-Tools]] &#x2705; |   | 
| [[Logon Scripts|Logon-Scripts]] &#x2705; | | [[Indicator Removal on Host|Indicator-Removal-on-Host]] &#x2705; |   | 
| [[Modify Existing Service|Modify-Existing-Service]] &#x2705; |  | Install Root Certificate ❌ |   | 
| [[Netsh Helper DLL|Netsh-Helper-DLL]] &#x2705; |  | [[InstallUtil|InstallUtil]] &#x2705; |   | 
| [[New Service|New-Service]] &#x2705; |  | Legitimate Credentials ❌ |   | 
| Path Interception ❌ |  | [[MSBuild|MSBuild]] &#x2705; |   | 
| Redundant Access ❌ |  | Masquerading ❌ |   | 
| [[Registry Run Keys / Start Folder|Registry-Run-Key]] &#x2705; |  | Modify Registry ❌ |   | 
| Scheduled Task ❌ |  | NTFS Extended Attributes ❌ |   | 
| [[Security Support Provider|LSA-Packages]] &#x2705; |  | [[Network Share Connection Removal|Network-Share-Connection-Removal]] &#x2705; |   | 
| [[Service Registry Permissions Weakness|Service-Registry-Permissions-Weakness]]  &#x2705; |  | [[Obfuscated Files or Information|Obfuscation-Files-or-Information]] &#x2705; |   | 
| Shortcut Modification ❌ |  | Process Hollowing |   | 
| Web Shell ❌ |  | Redundant Access ❌ |   | 
| Windows Management Instrumentation Event Subscription ❌ |  | Regsvcs/Regasm |   | 
| [[Winlogon Helper DLL|Winlogon-Helper-DLL]] &#x2705; | | Regsvr32 |   | 
|  | | Rootkit ❌ |   | 
|  | | Rundll32 |   | 
|  | | Scripting ❌ |   | 
|  | | Software Packing ❌ |   | 
|  | | Timestomp ❌ |   | 
