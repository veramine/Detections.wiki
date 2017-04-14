## Detection of suspicious Network Connections

The Veramine rules-based detection engine evaluates every new network connection and currently highlights processes that make an outbound network connection when the process binary had been downloaded from the internet or had arrived via an email attachment.  Here is a 'High' severity example of that type of detection:

[[images/e13-1.png]]

This detection is inserted with 'Medium' severity for any unsigned (but not downloaded) binary:

[[images/e13-2.png]]

## Potential False Positives

This detection algorithm occasionally incorrectly highlights a process as having loaded an unsigned DLL even when all DLLs were signed.  This is due to the architecture of the Veramine platform in that the binary signature status is verified server-side before being deemed signed.  DLLs are uploaded from the Veramine client to the Veramine server in serial from each sensor.  If several new, never-before-seen binaries are encountered in quick succession, the detection engine may treat a binary as unsigned when in fact it is signed.  When triaging these kind of alerts, you can double check the signature status on the binary detail page a few seconds after the binary is uploaded.

In other cases, a binary is signed by an out-of-date or expired certificate, such as in the case below that is untrusted by the Veramine certificate validation routine.

[[images/cert.png]]