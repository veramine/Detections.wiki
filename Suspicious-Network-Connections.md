## Detection of suspicious Network Connections

The Veramine rules-based detection engine evaluates every new network connection and currently highlights processes that make an outbound network connection when the process binary had been downloaded from the internet or had arrived via an email attachment.  Here is a 'High' severity example of that type of detection:

[[images/e13-1.png]]

This detection is inserted with 'Medium' severity for any unsigned (but not downloaded) binary:

[[images/e13-2.png]]