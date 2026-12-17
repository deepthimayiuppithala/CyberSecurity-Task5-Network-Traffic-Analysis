# Network Traffic Analysis Report

## Objective

To capture live network traffic using Wireshark and understand how different network protocols communicate.

## Capture Details

- Operating System: Kali Linux
- Tool: Wireshark
- Capture file: network_capture.pcap
- Total packets: 2367
- Capture duration: Approximately 4 minutes and 22 seconds
- File size: 1533 kB
- Encapsulation: Ethernet

## Protocols Identified

| Protocol | Packet Count | Purpose |
|---|---:|---|
| TCP | 2320 | Reliable data transmission |
| TLS | 881 | Encrypted communication |
| UDP | 29 | Connectionless data transmission |
| DNS | 21 | Domain name resolution |
| ICMP | 13 | Network connectivity testing |
| QUIC | 8 | Modern encrypted transport |
| HTTP | 4 | Web communication |
| ICMPv6 | 3 | IPv6 network communication |
| ARP | 2 | IP-to-MAC address resolution |

Protocol counts overlap because a packet can contain multiple protocol layers.

## Observations

- TCP was the most frequently captured transport protocol.
- TLS traffic indicated the presence of encrypted communication.
- Ping requests to the VirtualBox gateway (10.0.2.2) were successful with 0% packet loss.
- Ping requests to 8.8.8.8 resulted in 100% packet loss.
- DNS queries to 10.0.2.3 timed out.
- The local gateway was reachable, but external connectivity and DNS resolution tests were unsuccessful.
- The capture file was verified using capinfos, and protocol statistics were obtained using tshark.

## Conclusion

This task helped me understand packet capturing, protocol filtering and basic network troubleshooting. I successfully captured 2367 packets and identified multiple network protocols despite experiencing external connectivity issues during testing.
