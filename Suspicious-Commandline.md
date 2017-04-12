## Powershell command line arguments look suspicious



## Command line arguments look like password hash

This detection algorithm had been intended to highlight instances of attackers passing an NTLM password hash on the command line to an attack tool.  However, we have since adjusted this rule to always insert only "Low" severity detections due to the low rate of true positives.  

Most often, this is flagging legitimate activity, such as in the following two instances:

[[images/e5-1.png]]

.

[[images/e5-2.png]]