## Powershell command line arguments look suspicious

This detection algorithm highlights the common attacker behavior pattern where encoded and/or obfuscated powershell script is passed on the command line in an attempt to avoid detection.  Here are a couple examples:

[[images/e15-1.png]]

[[images/e15-2.png]]

A future version of the Veramine product may attempt to automatically deobfuscate the obfuscated script.  We also recommend the Veramine Memory Capture feature as a mechanism to investigate suspicious powershell commands. 

## Command line arguments look like password hash

This detection algorithm had been intended to highlight instances of attackers passing an NTLM password hash on the command line to an attack tool.  However, we have since adjusted this rule to always insert only "Low" severity detections due to the low rate of true positives.  

Most often, this is flagging legitimate activity, such as in the following two instances:

[[images/e5-1.png]]

.

[[images/e5-2.png]]