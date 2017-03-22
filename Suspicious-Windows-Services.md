## Detection of suspicious Windows services

The Veramine detection engine highlights several different potentially-interesting types of new Windows service creation or starting.  It detects instances where the service binary was downloaded by a browser from the internet.

[[images/e12a-1.png]]

It detects instances of a service starting where the service binary is unsigned, such as the following case of an infection:

[[images/e12b-2.png]]

It detects the start of the Remote Registry service, an event that might be normal on a particular host or may be indicative of an attacker wanting to leverage the registry remotely.  The example below highlights an instance where the Remote Registry service was periodically restarted, likely for legitimate purposes.

[[images/e11-1.png]]

In some cases, it can be difficult to know whether a particular unsigned or downloaded service binary is legitimate.  You can quickly get a better idea of the legitimacy of a particular indicator by looking to see if other indicators also highlighted a particular event.  For example, in the case of the SPPSvc above, three different indicators all pointed to this service as suspicious:

[[images/sppsvc.png]]

Clicking on the service binary, we also see that 49 different anti-virus engines all flag this binary as malicious.

[[images/sppsvc1.png]]

 best way to gain more confidence in a parti

The Veramine detection UI includes the anti-malware scan stats but that can sometimes be misleading.  More valuable is looking at a cluster of interesting behavior from multiple different signals and combine those signals to make a trust decision.  In the case of the SPPService above, there were three other detection signals in addition to the service binary being unsigned.  First,