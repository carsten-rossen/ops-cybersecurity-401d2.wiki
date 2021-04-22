https://www.rapid7.com/blog/post/2017/01/11/the-pros-cons-of-intrusion-detection-systems/

* NIDS: Network Intrusion Detection System
  * important to realize that a NIDS is not an end-all be-all solution
  * acts like a fire alarm: identifies potential threats
  * useful for raising awareness
* IPS: Intrusion Protection System
  * able to block potential threats
* HIDS: Host Intrusion Detection Systems
* IDSs can automate hardware inventories
* Cons of IDSs
  * will not block threats
  * usefulness depends on what you do with the information they give you
    * AKA: they require an experienced engineer to operate them
  * cannot see into encrypted packets, so these packets can slip into the network
  * frequent false positives
  * requires a signature library (list of threats)