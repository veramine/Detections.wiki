Winlogon is a part of some Windows versions that performs actions at logon. A Registry key can be modified that causes Winlogon to load a DLL on startup. Adversaries may take advantage of this feature to load adversarial code at startup for persistence.  You can learn more about this tactic at https://attack.mitre.org/wiki/Technique/T1004.

Veramine's detection engine flags several Winlogon-related persistence registry writes.  Here are two winlogon-related persistence detection examples:

[[images/e25-1.png]]

[[images/e22-1.png]]

You can read more information about tactics related to the Winlogon Helper DLL in the User's Guide hosted on the Veramine portal after logging in as a valid customer.