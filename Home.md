# PHSCAN - A lightweight port scanner written in C.

## Mode of operation

As for every Unix program on earth, _phscan_ offers a help switch (-h) which shows the following:
```
USAGE: phscan [hv|V] -p PORT1[[:-,]PORTN)] HOST1[/SUBNET | HOST2 ...])
-c                     Show colorized output
-h                     Show this help and exit
-j <threads>           Run the scan in parallel
                       Note that for this machine, 4 is the allowed maximum
-p <port[{:,-}range]>  Perform an IP address scanning on the specified port
-t <timeout>           Set socket connection timeout in ms
                       Defaults to: 100 ms
-v                     Show version information and exit
-V                     Enable verbose

Note 1: The port range shall be applied using one the following formats: "start:end"
"start-end" or "start,end"
Note 2: Subnets shall be specified using CIDR notation: "SUBNET/MASK"

Example usage 1: phscan -p 20:30 -H 192.168.1.1         Do a port scan from 20 to 30 on the given host
Example usage 2: phscan -p 80    -H 192.168.1.0/24      Do a host scan in search for open port 80
Example usage 3: phscan -p 10,20 -H 192.168.1.0/24      Perform both port and host scans
```

Modes of operation are port range on a single host (Example usage 1), single port on a given subnet (Example usage 2) and port range on a given subnet (Example usage 3). These are basic examples, but combinations shall be tried, e.g.:

```
phscan -c -V -p 150-3000 www.google.se 10.10.10.128/25 www.github.com
```

, where _phscan_ will scan the port range [150-3000] on the specified hosts, printing verbose information and showing colorized output. Note that, by default, if no (-V) is provided, only open ports will be shown. If all ports (i.e., closed ones) are to be shown as well, (-V) must be used.


## Limitations
Although the current version is functional, the port scanning technique used is the TCP connect(), i.e., a full three-way-handshake. This is of course slow and requires more packets to be sent to the server. Other techniques e.g. half-open shall be implemented in the future.

## TODO
* Implement threaded scan
* Support more scanning techniques
