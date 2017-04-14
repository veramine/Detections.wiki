## Elevated process launches interactive shell child process

The Veramine detection engine highlights instances of a high privileged process such as svchost.exe or services.exe spawning a child process that an attacker could use as an interactive shell or command prompt.  More specifically, this algorithm detects the following condition:

- Parent process owner is LocalSystem, LocalService, NetworkService.
- (Or) Parent process is running as a Windows Service.
- Child process is powershell.exe or cmd.exe.

This detection highlights remote command execution utilities such as PSEXEC.

[[images/e1-2.png]]

This detection also highlights instances of a Metasploit attacker issuing the 'getsystem' command that spawns a cmd.exe to write to a named pipe (https://blog.cobaltstrike.com/2014/04/02/what-happens-when-i-type-getsystem/):

[[images/e1-3.png]]

This approach has also detected instances of a high privileged process launching suspicious-looking Powershell:

[[images/e1-5.png]]

## Browser launches suspicious child process

The Veramine detection engine includes rules-based detections for several parent-child process combinations that are commonly seen in attacks and rarely seen in legitimate operation.  The Veramine ML Process Profiling provides this capability much more extensively.  Here is an instance of a rules-based detection:

[[images/r4-1.png]]

## Detecting Commonly Used Attacker processes

There exists a set of built-in Windows commands (net localgroup administrator, whoami, etc) that are often used by attackers but less often by normal users in day-to-day operations.  This list of processes and command line arguments is configurable.  Here are a couple examples of this detection opportunity in action:

[[images/r2-1.png]]

[[images/r2-2.png]]

## Unsigned binary in Windows directory launches rundll32.exe

Metasploit and some other exploitation frameworks sometimes place and launch an unsigned binary in the Windows directory and then launch child rundll32.exe processes using that unsigned binary.  This is a common Metasploit pattern.  The Veramine rules-based detection algorithm highlights incidents of this pattern.

## Process Launches without opting in to ASLR and/or DEP

Instances of this detection algorithm are marked as "Low" severity because many, many commonly-used, safe-to-execute processes do not opt in to one of ASLR and/or DEP.  This detection algorithm is most useful to corroborate other detection results.  On an even moderately-sized installation of the Veramine product, you will exhaust your patience if you attempt to review every detection in this category.

[[images/m-1.png]]

## Investigating Potential False Positives

We have seen several instances where software updaters use cmd.exe as part of the update process. For example, here is a case of an updater deleting itself via cmd.exe:

[[images/e1-4.png]]

Similar situation with Flash Player updating itself:

[[images/e1-7.png]]

Sometimes the command being run seems innocuous and therefore can be marked as safe or hidden.  Here's an instance of ruby running as a privileged user launching cmd.exe but running a probably-safe git command.

[[images/e1-6.png]]

On Intel-based systems, we commonly see the Microsoft-signed Intel Common User Interface binary running as Local System and launching dynamically-generated batch files from the Windows directory via cmd.exe:

[[images/e1-8.png]]

On developer systems, we often see the VMWare Tools daemon spawning a child cmd.exe.  This is a straightforward instance of launching a batch script from a trusted location so it's fairly easy to understand.

[[images/e1-9.png]]

Each detection instance is always grouped into a "bucket" with all other instances having the same process name and digital signature.  So in each of these instances of false positives, a security analyst can briefly review the situation and mark trusted processes and trusted instances of interactive shell process spawning as safe to hide the bucket from appearing by default.