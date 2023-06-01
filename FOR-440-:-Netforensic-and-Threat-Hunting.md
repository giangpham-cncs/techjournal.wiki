## Lab 2B - Traffic Acquisition
* Tcpdump, is usually used to capture packets and analyze network protocols
  * tcpdump -i <interface>
  * tcpdump -A (print packet content)
  * tcpdump -c <num> (exit after num packets)
  * tcpdump -v (verbose e.g., TTL, ICMP checksum etc.)
  * tcpdump –vv (even more verbose)

* Expressions:
  * tcpdump port <port>
  * tcpdump dst host <host>
  * tcpdump src host <host>
  * tcpdump length <length> (packet >= length)
  * tcpdump tcp (ip proto p or ip6 proto p, where p=tcp)
