https://www.jscape.com/blog/implementing-the-cia-triad-when-transferring-files-through-the-internet

* encryption solutions
  1. data at rest
    * achieved through SSL
  2. data in transit
    * achieved through disk-level encryptions
* encryption --> confidentiality
* MFA is also a good solution to confidentiality
* integrity is achieved through hash functions and digital signatures
* setting up failover servers achieves higher rates of availability
  * called an HA (high availability) cluster 
* the JSCAPE MFT Server incorporates all three elements of the CIA Triad.


https://www.howtogeek.com/67241/htg-explains-what-are-md5-sha-1-hashes-and-how-do-i-check-them/

* hashes are the products of cryptographic algorithms 
* can use hashes to make sure a downloaded file hasn't been corrupted
collision: when two pieces of data produce the same hash value
* you can generate a hash function in the terminal (for any (major) OS
