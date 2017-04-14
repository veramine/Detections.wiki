## Detecting Elevation of Privilege attacks via Suspicious Image Loads

We often see the following pattern in local privilege escalation (LPE):

 - User mode application loads a kernel mode driver to enumerate offsets.
 - User mode application triggers the driver vulnerability.
 - Exploit runs and launches a new process at high privilege.

Any binaries that were loaded as a driver and then subsequently loaded by a user mode process trigger this detection.  Here are two examples:  

[[images/r1-1.png]]

[[images/r1-2.png]]

Not every single instance of this detection will be an elevation of privilege attack.  We have seen the following legitimate instances of a user mode application loading a driver file:

- Dropbox indexing files
- Anti-malware engines scanning files
- Explorer.exe browsing files
- Video playback applications loading video driver

When investigating an instance of this type of detection, answer is in the context.  For example, this is a clear elevation of privilege attack:

[[images/r1-3.png]]

But TeamViewer loading vga.dll, and seeing that pattern on multiple or dozens of systems across your enterprise network?  That might be ok.

## Detecting DLL side-loading attacks

Some software is not careful about specifying the path from which it loads a particular DLL.  In these cases, if an attacker is able to place a malicious DLL with a specific name in the directory from which the software loads, the software may load the attacker's malicious DLL.  We can detect this using the Veramine rules-based detection engine by evaluating every image load for this condition:

- If the process binary is signed
- If the loaded binary is either unsigned or signed by a different publisher than the process binary
- If the image load path is the same as the process's current working directory
- If the image load path is not in the Windows directory, the Program Files directory, or the Program Files (x86) directory
- The process is not in an allow list, which currently includes common shells, editors, development environments, and file storage technologies.

Here's an example of a successful detection of this type of attack.

[[images/e7-1.png]]

## Browser loads suspicious DLL

The Veramine detection engine includes rules-based detection capability to highlight instances of specific processes loading specific DLLs where the combination is commonly seen in attacks.  The Veramine ML Process Profiling provides this capability much more extensively.  Here is an instance of a rules-based detection:

[[images/r3-1.png]]

## Detecting binaries downloaded from the internet and loaded

Modern browsers and email clients add an Alternate Data Stream when writing binaries, indicating that the file had been downloaded from the internet.  The Veramine sensor includes this metadata within the ImageLoad message, allowing rules-based Veramine detection engine to highlight instances where a process loaded a binary that had been downloaded from the internet or had been attached to an email.  Here's an example of that type of detection:

[[images/e7-2.png]]