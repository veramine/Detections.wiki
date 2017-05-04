Regsvr32.exe is a command-line program used to register and unregister object linking and embedding controls, including dynamic link libraries (DLLs), on Windows systems. Regsvr32.exe can be used to execute arbitrary binaries.  Adversaries may take advantage of this functionality to proxy execution of code to avoid triggering security tools that may not monitor execution of, and modules loaded by, the regsvr32.exe process because of whitelists or false positives from Windows using regsvr32.exe for normal operations. Regsvr32.exe is also a Microsoft signed binary.

Regsvr32.exe can also be used to specifically bypass process whitelisting using functionality to load COM scriptlets to execute DLLs under user permissions. Since regsvr32.exe is network and proxy aware, the scripts can be loaded by passing a uniform resource locator (URL) to file on an external Web server as an argument during invocation. This method makes no changes to the Registry as the COM object is not actually registered, only executed. This variation of the technique has been used in campaigns targeting governments.  You can read more about these Regsvr32.exe attacker techniques at https://attack.mitre.org/wiki/Technique/T1117.  

The Veramine detection engine reports instances where Regsvr32.exe exhibits suspicious image load patterns often associate with malicious usage.  This detection mechanism is not foolproof as legitimate usage sometimes exhibits similar image load patterns.  However, we have found that this rules detection algorithm detects the majority of malicious regsvr32.exe usage and filters out much of the noise from legitimate regsvr32.exe executions.  Here's an example detection:

[[images/e35-3.png]]

With one click of the process detail link, we can see that this particular instance of regsvr32.exe also launched a child process, unusual behavior diverging from its norm.  However, the legitimate use of regsvr32.exe by a wide variety of different types of software can make detecting malicious use of regsvr32.exe more difficult.  For example, on this simple demo environment, a search in the detections interface for "regsvr" shows several different detections that look suspicious, in addition to the x86.dll indicator highlighted above:

[[images/regsvr32.png]]




For more information about these types of Image Load detection algorithms, please review the Veramine User's Guide available after logging in to the Veramine portal.