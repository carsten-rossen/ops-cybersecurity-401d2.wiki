https://www.varonis.com/blog/what-is-mimikatz/

Mimikatz was originally created as a "proof of concept to show Microsoft that their authentication protocols were vulnerable to attack."
* now it is one of the most used pen testing tools
* Mimikatz is continuously updated

Mimikatz allows users to "view and save authentication credentials like Kerberos tickets."
* attackers use Mimikatz to steal credentials and escalate privileges

Mimikatz techniques:
* pass-the-hash
* pass-the-ticket
* over-pass the hash (pass the key)
* Kerberos golden ticket
* Kerberos silver ticket
* pass-the-cache

Mimikatz is downloadable via GitHub.

Mimikatz runs in the console.
* needs to run as admin to function completely

Mimikatz has modules that let you do other things, like:
* crypto module: lets you list and export certificates and their private keys
* kerberos module: extract and manipulate Kerberos tickets
* service module: start, stop, disable, etc Windows services
