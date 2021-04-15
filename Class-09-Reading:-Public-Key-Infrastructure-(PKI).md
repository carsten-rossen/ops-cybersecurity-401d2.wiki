https://www.ssh.com/academy/pki

PKI: Public Key Infrastructure
* for authenticating users and devices in the digital world
* relies on digital signature technology
  * uses public key cryptography

Entity: User or device that has a key
* the purpose of PKI is to securely associate a key with an entity

CA: Certificate Authority
* trusted party signing the document associating the key with the device
* CAs are hierarchical

Common Uses of Certificates
* Secure Web Sites - HTTPS
  * uses SSL protocol, or TLS (newer and more common)
  * prevents on-path attacks
* Authenticating users and computers - SSH
* Email signing and encryption

Security Limitations of Public Key Infrastructure
* any CA can sign a certificate for any entity
  * only limited trust should be placed on certificates from public certificate authorities


https://www.youtube.com/watch?v=3yuad7_bszE
* good video about PKI
* digital certificates have the X.509 format