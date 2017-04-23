An adversary may attempt to block indicators or events from leaving the host machine. In the case of network-based reporting of indicators, an adversary may block traffic associated with reporting to prevent central analysis. This may be accomplished by many means, such as stopping a local process or creating a host-based firewall rule to block traffic to a specific server. You reach read more about this attacker technique at https://attack.mitre.org/wiki/Technique/T1054.

The Veramine sensor resists attacker attempts to stop the driver or service.  That resistance mechanism is described at [[Disabling-Security-Tools]].

 to attempts to resist

 preserves server-side a single copy of every binary that was loaded by any process on any system where the Veramine sensor is installed.  Each time the sensor reports an image load for a new hash, it also queries the server asking if the server would like the file uploaded.  The server will request a file upload from the first sensor that encounters each new file.

Having a copy of the binary server-side allows us to process every binary with the Veramine Binary Analysis Pipeline (BAP) to discover characteristics about each binary and assess a suspicion score to it.  However, we also preserve a copy of every file loaded to serve it up via the Veramine portal on demand as a download to any customer who has ever encountered the binary.  Preserving binaries and making them easily available from the server (where attackers are unable to tamper) helps mitigate the file deletion risk. Customers under contract may request more information about the types of files automatically uploaded and the accessibility of each.

[[images/download.png]]