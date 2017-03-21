## Detecting Process Injection

Attackers often attempt to evade detection by causing a trusted process to execute code on behalf of a malicious process.  The Veramine detection engine has several ways to detect this with one being the evaluation of every instance of one process starting a new thread in a remote process.  This type of operations happens very, very frequently in legitimate ways not related to attacker activity so the innovation here is not only in the capture or logging of the remote thread creation but also in the evaluation of the legitimacy of the operation.  The Veramine rule-based algorithm works by assessing the trustworthiness of the process initiating the remote thread creation operation and evaluating the module and function at which the remote thread is started.  These rule-based algorithms work in parallel with the Veramine ML algorithms described separately.

As mentioned with the [[E2]] detection description, some password dumping tools (Mimikatz being the most popular) work by opening lsass.exe process memory and scanning for certain bytes.  Others start a remote thread in lsass to find cleartext passwords.  Here is an example detection of that type of activity:

[[images/e3-1.png]]

Here's an example detection of Metasploit 'migrate' activity from an untrusted process to a trusted one:

[[images/e3-2.png]]

## Potential False Positives

As with some of the other rules-based detections, an initial tuning period where an experienced analyst reviews the automatically-created detection buckets can dramatically filter out subsequent noise.  Remote thread creation by an unsigned process or a process signed by a publisher not trusted by the user is a common case of flagging legitimate activity.  The Veramine detection engine provides all the information necessary for an analyst to make a trust decision about the activity and choose to not display (hide) subsequent activity where processes with the same name signed by the same publisher start a remote thread in a remote process.  Currently, all remote thread creation into any target process by a particularly named and signed process is grouped into the same bucket so a trust decision can be made initially and all subsequent related activity grouped together for later triaging if needed.  

Here's an example of the unsigned (but legitimate) VirtualKD process starting a remote thread in a VMWare process to load its DLL needed for kernel-mode debugging.  This pattern of an untrusted process starting a thread at kernel32!LoadLibraryW might indicate attacker activity in another context but in this particular context on this particular developer's workstation it is normal and therefore would be marked as Safe and Hidden for this particular customer context.  The hyperlinks shown in this screenshot lead directly to all metadata about the source and target processes, their loaded modules, their network connections, the user context from which each is running, the anti-malware status of process binaries, etc.  This type of information hopefully will enable analysts to make quick trust decisions about this category of process injection and then move on or flag for further watching.

[[images/e3-3.png]]

Our detection algorithm includes a list of common remote thread start functions (mostly in ntdll.dll) that are most likely to be safe to reduce the noise.  That list, of course, does not include LoadLibrary.

Most legitimate software that starts a remote thread in another process is signed by a reputable publisher.  In each of those cases, Veramine customers can assess based on the software they have installed whether that particular software publisher should be trusted.  Most people using our software have chosen to trust any software published by their anti-malware software vendor to reduce the instances of remote thread creation they need to review in the detections interface.  For most detection algorithms ([[E7]] being a key example) we do not insert visible-by-default detection rows when software signed by a Trusted publisher, a customer-specific setting, starts a remote thread in another process.  However, the first time a new binary is executed, we often need to evaluate the legitimacy of a remote thread creation before we have fully extracted necessary metadata from the process binary and the target module in which the thread is started.  In those cases, there may be additional noise until the point in time at which we have uploaded, evaluated, and extracted necessary information to make an accurate trust decision.  As soon as any customer has uploaded the particular process or module binary and our binary analysis pipeline completes its initial triage, the relevant trust whitelist engages as part of the evaluation process.  In this example below, this remote thread create was sent from the sensor before it had uploaded the process binary so this results in extra noise in the detections log.  Subsequent instances of Skype creating a remote thread in explorer would not be flagged because both are Microsoft-signed binaries and the start address was actually at a safe exported function.

[[images/e3-4.png]]
The most common type of unwanted noise related to this detection algorithm is that of anti-malware engines or other software performing legitimate process injection for legitimate purposes, especially instances of this before the client has had a chance to upload the binary.  Here's what the detections look like for the Kaspersky anti-malware product.

[[images/e3-6.png]]

While not necessarily a security issue, this detection algorithm also sometimes highlights one process manipulating another process to induce non-intended behavior.  For example, here's a process called "Cheat Engine" debugging the game called "Legend of Mir".  In this case, the Cheat Engine was signed, legitimate(ish) software.  If this particular customer had desired to no longer see this type of process injection in the list of detections, they could add the publisher "Cheat Engine" to the list of trusted publishers.

[[images/e3-5.png]]

