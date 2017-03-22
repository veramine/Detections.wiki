## Detection of suspicious Windows services

The Veramine detection engine highlights several different potentially-interesting types of new Windows service creation or starting.  It detects instances where the service binary was downloaded by a browser from the internet.

[[images/e12a-1.png]]

It detects instances of a service starting where the service binary is unsigned, such as the following case of an infection:

[[images/e12b-1.png]]

It detects the start of the Remote Registry service, an event that might be normal on a particular host or may be indicative of an attacker wanting to leverage the registry remotely.  The example below highlights an instance where the Remote Registry service was periodically restarted, likely for legitimate purposes.

[[images/e11-1.png]]