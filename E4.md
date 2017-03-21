## Detecting local privilege escalation attackers

If an attacker gains a low-privileged user-level foothold on a system, they may attempt to exploit a vulnerability in a kernel-mode driver or privileged user-mode process to elevate privileges in order to dump passwords or install a persistence mechanism.  The Veramine sensor tracks the state of a particular process's Windows token and sends instances of that token changing to the Veramine server for analysis.  The Veramine rules-based detection algorithm will alert in the following cases:

Alert with "Medium" severity:
- Process previously not running as admin switches to running as Local System
- Process not running as admin launches a child process running as Local System

Alert with "Low" severity:
- Process previous running at Medium Integrity Level and switches to High Integrity Level
- (or) Process previously running at Low Integrity and switches to Medium

Here are two examples of Medium severity alerts for the same process launch:

[[images/e4-1.png]]

The Low severity alerts are likely to be more relevant when investigating an incident flagged by either a different detection algorithm or a signal from a different source.  The reason is because every click through a UAC prompt will result in a token change from Medium to High.  Some of these may be an exploit attempting to bypass UAC but more often this detection type is flagging legitimate clicks through the UAC dialog, such as the following:

[[images/e4-2.png]]

However, this can sometimes also highlight malicious activity.  As an example, here is an unusually-named, unsigned binary running at Medium integrity that launches a child process vssadmin at High integrity:

[[images/e4-3.png]]

It's hard to know for sure based only on this information whether this was an instance of a user clicking on a legitimate UAC prompt from a legitimate application or an attempt to bypass UAC.  However, one additional click on the parent process link gives us an idea:

[[images/e4-4.png]]

From this process detail, we can tell that the parent process is less likely to be legitimate software due to the following factors:

- The process binary is loaded from a user's AppData directory (not a more trusted "Program Files" location)
- The child process is actually attempting to delete the volume shadow copy system backup files, likely in advance of encrypting files and demanding a ransom to unencrypt.

This particular investigation can be completed by making just one more click on the process binary link and seeing that 51 anti-malware engines detect this file as malicious.

[[images/e4-5.png]]

At this point, the analysis can switch to an IR and the Veramine instrumentation can be used to quickly prevent the process from loading elsewhere on the network and can show any other places where this same binary has already been executed.  If a deeper investigation were warranted, one could also investigate any outbound network connections made by this sequence of processes, any registry writes, any process injection, and could ascertain the sequence of events that led to the binary first appearing on this host and being run.