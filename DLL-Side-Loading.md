Windows programs may specify DLLs that are loaded at runtime. Programs that improperly or vaguely specify a required DLL may be open to a vulnerability in which an unintended DLL is loaded. Side-loading vulnerabilities specifically occur when Windows Side-by-Side (WinSxS) manifests1 are not explicit enough about characteristics of the DLL to be loaded. Adversaries may take advantage of a legitimate program that is vulnerable to side-loading to load a malicious DLL.  More background on this attacker tactic available at https://attack.mitre.org/wiki/Technique/T1073.

Veramine detects this condition by evaluating every image load made by every process.  We have a number of heuristics we use to highlight the image loads that match the criteria of a DLL side-loading attack.  Here is an example detection of this type of attack:

[[images/e7-1.png]]

For full details about our DLL Side-Loading tactic detection, please login to the Veramine portal and review the User's Guide Image Loads detection category.
