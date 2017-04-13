## Potential Elevation of Privilege Weakness

The Veramine sensor also detects weaknesses where the endpoint could be vulnerable to local elevation of privilege attacks.  These detections are not cases of flagging elevation of privilege attacks but rather noting opportunities for attackers that should be evaluated and mitigated.  Here are two examples:

[[images/m4-1.png]]

[[images/m4-2.png]]

## Potential Weakening of system security

The Veramine sensor detects instances of a high privileged process weakening the access control list in such a way that lower privileged users may be able to tamper with the binary.  These detections are not flagging attempts at elevation of privilege but rather noting opportunities for attackers that should be evaluated and mitigated.  Here is an example: two examples:



## Investigating Potential False Positive cases

We encounter known-safe instances of this pattern every day.  This detection is not meant to highlight potential attacks, only weaknesses that may point to mitigation opportunities.  