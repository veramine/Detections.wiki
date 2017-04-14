The MITRE ATT&CK Matrix™ is an overview of the attacker tactics and techniques.  You can learn more about the ATT&CK model at  [https://attack.mitre.org/wiki/Main_Page](https://attack.mitre.org/wiki/Main_Page). It visually aligns individual techniques under the tactics in which they can be applied. Some techniques span more than one tactic because they can be used for different purposes.  

At Veramine we believe this matrix is a helpful way for defenders to think about coverage and we are making an effort to describe Veramine's detection and response capabilities in the context of this matrix.


| Persistence |  Privilege Escalation | Defense Evasion | Credential Access | Discovery | Lateral Movement | Execution | Collection | Exfiltration | Command and Control |
|-------------|-----------------------|-----------------|-------------------|-----------|------------------|-----------|----------------|--------------|---------------------|
| [[Accessibility Features|Persistence:-Accessibility-Features]] &#x2705; | [[Accessibility Features|Persistence:-Accessibility-Features]] &#x2705; | Binary Padding | Credential Access 1 | Discovery 1 | Lateral Movement 1 | Execution 1 | Collection 1 | Exfiltration 1 | Command and Control 1 |
| AppInit DLLs &#x2705; | AppInit DLLs | Bypass User Account Control | Credential Access 2 | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| Authentication Package | Bypass User Account Control | Code Signing | Credential Access 2 | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| Basic Input/Output System | DLL Injection | Component Firmware | Credential Access 2 | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| Bootkit | DLL Search Order Hijacking | Component Object Model Hijacking | Credential Access 2 | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| Change Default File Association | Exploitation of Vulnerability | DLL Injection | Credential Access 2 | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| Component Firmware | File System Permissions Weakness | DLL Search Order Hijacking | Credential Access 2 | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| Component Object Model Hijacking | Legitimate Credentials | DLL Side-Loading | Credential Access 2 | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| DLL Search Order Hijacking | Local Port Monitor | Disabling Security Tools | Credential Access 2 | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| External Remote Services | New Service | Exploitation of Vulnerability | Credential Access 2 | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| File System Permissions Weakness | Path Interception | File Deletion | Credential Access 2 | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| Hypervisor | Scheduled Task | File System Logical Offsets | Credential Access 2 | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| Legitimate Credentials | Service Registry Permissions Weakness | Indicator Blocking | Credential Access 2 | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| Local Port Monitor | Web Shell | Indicator Removal from Tools | Credential Access 2 | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| Logon Scripts | | Indicator Removal on Host | Credential Access 2 | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| Modify Existing Service |  | Install Root Certificate | Credential Access 2 | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| Netsh Helper DLL |  | InstallUtil | Credential Access 2 | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| New Service |  | Legitimate Credentials | Credential Access 2 | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| Path Interception |  | MSBuild | Credential Access 2 | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| Redundant Access |  | Masquerading | Credential Access 2 | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| Registry Run Keys / Start Folder |  | Modify Registry | Credential Access 2 | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| Scheduled Task |  | NTFS Extended Attributes | Credential Access 2 | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| Security Support Provider |  | Network Share Connection Removal | Credential Access 2 | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| Service Registry Permissions Weakness |  | Obfuscated Files or Information | Credential Access 2 | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| Shortcut Modification |  | Process Hollowing | Credential Access 2 | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| Web Shell |  | Redundant Access | Credential Access 2 | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| Windows Management Instrumentation Event Subscription |  | Regsvcs/Regasm | Credential Access 2 | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
| Winlogon Helper DLL | | Regsvr32 | Credential Access 2 | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
|  | | Rootkit | Credential Access 2 | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
|  | | Regsvr32 | Credential Access 2 | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
|  | | Rundll32 | Credential Access 2 | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
|  | | Scripting | Credential Access 2 | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
|  | | Software Packing | Credential Access 2 | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |
|  | | Timestomp | Credential Access 2 | Discovery 2 | Lateral Movement 2 | Execution 2 | Collection 2 | Exfiltration 2 | Command and Control 2 |

| Tables        | Are             | Cool  |
| ------------- |:---------------:| -----:|
| col 3 is      | right-aligned   | $1600 |
| col 2 is      | centered        |   $12 |
| zebra stripes | are neat        |    $1 |


[I'm a relative reference to a repository file](Persistence:-Accessibility-Features)
[[Link Text|Persistence:-Accessibility-Features]]

Markdown | Less | Pretty
--- | --- | ---
*Still* | `renders` | **nicely**
1 | 2 | 3

Emphasis, aka italics, with *asterisks* or _underscores_.

Strong emphasis, aka bold, with **asterisks** or __underscores__.

Combined emphasis with **asterisks and _underscores_**.

Strikethrough uses two tildes. ~~Scratch this.~~

Yes &#x2705;
No &#x274E;
&#x274C;

