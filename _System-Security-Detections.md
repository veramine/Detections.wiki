## Potential Elevation of Privilege Weakness

The Veramine sensor also detects weaknesses where the endpoint could be vulnerable to local elevation of privilege attacks.  These detections are not cases of flagging elevation of privilege attacks but rather noting opportunities for attackers that should be evaluated and mitigated.  Here are two examples:

[[images/m4-1.png]]

[[images/m4-2.png]]

## Potential Weakening of system security

The Veramine sensor detects instances of a high privileged process weakening an Access Control List (ACL) in such a way that lower privileged users may be able to tamper with the binary.  These detections are not necessarily flagging elevation of privilege attacks but rather noting elevation of privilege opportunities that should be evaluated and mitigated.  Here is an example: 

[[images/m4-3.png]]

## Investigating Potential False Positive cases

We encounter known-safe instances of this pattern every day.  This detection is not meant to highlight potential attacks, only weaknesses that may point to mitigation opportunities.  