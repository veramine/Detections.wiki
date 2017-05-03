Windows shared drive and Windows Admin Shares connections can be removed when no longer needed. Net is an example utility that can be used to remove network share connections with the net use \\system\share /delete command.  Adversaries may remove share connections that are no longer useful in order to clean up traces of their operation.  You can read more about this attacker technique at https://attack.mitre.org/wiki/Technique/T1126.

The Veramine product detects this type of behavior by flagging commands run that are often used by attackers and rarely executed by normal users.  This type of detection mechanism sweeps up a wide variety of both authorized and unauthorized behavior.  This algorithm is not specifically focused on detection removal of network shares but instead captures many different legitimate commands that are attractive to attackers.  Here's an example of the types of commands that are flagged by this algorithm:

[[images/r2.png]]

You can read more about detection algorithms executed in response to process creation in the Veramine User's Guide after logging in to the Veramine portal.