DLL injection is used to run code in the context of another process by causing the other process to load and execute code. Running code in the context of another process provides adversaries many benefits, such as access to the process's memory and permissions. It also allows adversaries to mask their actions under a legitimate process. A more sophisticated kind of DLL injection, reflective DLL injection, loads code without calling the normal Windows API calls, potentially bypassing DLL load monitoring. Numerous methods of DLL injection exist on Windows, including modifying the Registry, creating remote threads, Windows hooking APIs, and DLL pre-loading.  You can read more about this tactic at https://attack.mitre.org/wiki/Technique/T1055.

The Veramine detection engine reports several different types of DLL injection.  Here's an example of a malicious process running as a normal user creating a remote thread in a safe process in an attempt to avoid detection:

[[images/inject1.png]]

Here's an example of an elevated credential dumping tool starting a remote thread in lsass to access password hashes:

[[images/inject2.png]]

Here's an example of an attacker launching a trusted, signed process from a directory where they had placed a malicious DLL to be loaded:

[[images/e7-1.png]]


The Veramine sensor tracks the state of each process token and reports any token changes to the server-side Veramine detection engine.  In cases of an unexpected Integrity Level (IL) change from Medium to High, the detection engine reports a possible UAC bypass.  (Other types of token changes are reported as potential local elevation of privilege attacks.)  These Medium IL -> High IL detections are added as "Low" severity because these integrity level changes could also happen as a result of the user clicking through a UAC prompt.  Here is an example of a legitimate case of an Administrator launching an elevated command prompt:

[[images/uac-1.png]]

Here's what happens what the Veramine sensor reports in response to a user clicking the "Show Processes from All Users" button in the task manager.  [[images/uac-7.png]]

[[images/uac-2.png]]

At first glance, a true UAC bypass may look similar.  Metasploit's windows/local/bypassuac_injection exploit, for example, launches a child notepad.exe and then starts a remote thread in that new process to perform the UAC bypass via the sysprep DLL hijack method described at https://github.com/hfiref0x/UACME.  Here's an example of Veramine detecting that event:

[[images/uac-3.png]]

However, the context presented in the Veramine portal surrounding that event gives enough clues to determine this one is different.  First, we report the process injection into the notepad.exe process that initiated the UAC bypass:

[[images/uac-5.png]]

You can also see from the notepad.exe and sysprep.exe process tree that this process sequence is suspicious:

[[images/uac-4.png]]

We hope to enhance this detection in the future to reduce the types of false positives from legitimate UAC elevations and report only suspicious potential UAC bypasses.  In the meantime, we encourage review of the Token Change tactic detection description included in the User's Guide available after logging in to the Veramine portal.