A port monitor can be set through the AddMonitor API call to set a DLL to be loaded at startup. This DLL can be located in C:\Windows\System32 and will be loaded by the print spooler service, spoolsv.exe, on boot. Alternatively, an arbitrary DLL can be loaded if permissions allow writing a fully-qualified pathname for that DLL to HKLM\SYSTEM\CurrentControlSet\Control\Print\Monitors. The spoolsv.exe process also runs under SYSTEM level permissions. 
 Adversaries can use this technique to load malicious code at startup that will persist on system reboot and execute as SYSTEM.

Veramine's detection engine highlights additions or modifications to registry keys under HKLM\SYSTEM\CurrentControlSet\Control\Print\Monitors as can be seen in the following example detection:

[[images/e24-1.png]]

However, we have seen some instance of the AddMonitor API not write a Monitors registry entry.  For example, if the DLL being loaded is not a valid print driver and/or does not export particular required functions, the Print Spooler will load and execute the potentially malicious DLL and then immediately unload it leaving no trace in the registry.  It would be very difficult to discover this operation without a solution that tracks image loads.  For this reason, the Veramine detection engine also highlights any unknown, new, or suspicious Print Spooler service DLL image loads.  Here's an example where the Print Spooler loaded a new DLL for the first time at a particular customer:

[[images/e23-1.png]]

The ricA5Hcd.dll in this particular case was a legitimate RICOH Printer Driver that happened to be unsigned, adding to the detection engine's suspicion of the file.  When first installing the Veramine product, most of the Print Spooler unknown DLL image load detections will not be attacks.  Only over time as "normal" is automatically discovered will the fidelity of this detection algorithm improve.  For this reason, detections from this algorithm are marked with "Low" severity and might be most useful when combined with other related indicators. 

For more information about our Local Port Monitor tactic detection mechanism, please login to the Veramine portal and review the User's Guide Registry Writes and Image Loads detection categories.