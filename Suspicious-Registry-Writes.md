## Detecting the creation of registry-based autoruns

In many cases (but now always), attackers desire to persist beyond a reboot that will terminate any running processes.  Malicious software often chooses to do this by writing to the registry at specific autostart execution points.  The Microsoft SysInternals Autoruns tool ([[https://technet.microsoft.com/en-us/sysinternals/bb963902.aspx]]) is a helpful way to get a current snapshot of all the currently active autoruns.  The Veramine sensor sends metadata about registry writes to the server and the rules-based detection algorithm evaluates those to determine if any created a new autorun.

The current algorithm flags the most common registry-based autorun writes but this algorithm does not attempt to make a determination about the trustworthiness of the software performing this registry write.  Here is an example of malicious autorun creation:

[[images/e6-1.png]]

Here we see a similar registry key written but this time by legitimate, authorized software:

[[images/e6-2.png]]

Thankfully, the creation of registry-based autoruns is not super common so this detection algorithm does not generate a huge amount of noise.