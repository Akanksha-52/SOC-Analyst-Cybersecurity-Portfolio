# Network Traffic Analysis Using Wireshark

## 1. Project Overview
This project focuses on network traffic capturing and analysis using Wireshark. The objective was to understand network communication, analyze different protocols, identify TCP connection behavior, and troubleshoot network traffic using packet analysis.

## 2. Objectives
- Understand network packet capturing and analysis.
- Analyze HTTP, DNS and DHCP protocols.
- Understand TCP three-way handshake.
- Analyze TCP flags such as SYN and ACK.
- Identify TCP retransmissions.
- Understand Wireshark packet coloring rules.
- Practice capture and display filters.
- Develop basic network troubleshooting skills.

## 3. Tools Used
- Wireshark
- Windows
- Web Browser
- Networking Protocols

## 4. Practical Tasks Performed

### Task 1: Network Packet Capturing
- Selected an active network interface (Wi-Fi/Ethernet).
- Started live packet capturing.
- Observed packets exchanged between devices.
- Saved captured traffic for further analysis.

### Task 2: HTTP Traffic Analysis
- Applied the HTTP display filter.
- Analyzed HTTP GET and POST requests.
- Observed HTTP request and response packets.
- Understood client-server communication.

**Display Filter:**
`http`

### Task 3: DNS Analysis
- Applied the DNS display filter.
- Analyzed DNS queries and responses.
- Observed domain name resolution into IP addresses.
- Identified successful DNS responses and DNS error responses where available.

**Display Filter:**
`dns`

### Task 4: DHCP Analysis
- Applied the DHCP display filter.
- Analyzed the DHCP DORA process:
  - Discover
  - Offer
  - Request
  - Acknowledgement
- Understood how devices obtain IP addresses dynamically.

**Display Filter:**
`dhcp`

### Task 5: TCP Three-Way Handshake Analysis
- Analyzed TCP connection establishment.
- Identified the three stages:
  - SYN: Client requests a connection.
  - SYN-ACK: Server responds to the request.
  - ACK: Client acknowledges the response.
- Used TCP flag filters to identify handshake packets.

**Display Filters:**

`tcp.flags.syn == 1`

`tcp.flags.ack == 1`

`tcp.flags.syn == 1 && tcp.flags.ack == 1`

### Task 6: TCP Retransmission Analysis
- Applied the TCP retransmission display filter.
- Observed packets identified as retransmissions by Wireshark.
- Understood that retransmissions may occur when acknowledgements are not received as expected.
- Learned how retransmissions can help investigate possible packet loss or network congestion.

**Display Filter:**

`tcp.analysis.retransmission`

### Task 7: Wireshark Coloring Rules
- Explored Wireshark packet coloring rules.
- Understood how different packet colors help distinguish network protocols and packet conditions.
- Observed how coloring rules make packet analysis easier.
- Used packet colors to quickly identify specific traffic patterns.

### Task 8: Capture and Display Filters

**Capture Filters:**
- `port 80`
- `port 53`
- `port 67 or port 68`
- `tcp`

**Display Filters:**
- `http`
- `dns`
- `dhcp`
- `tcp`
- `udp`
- `tcp.flags.syn == 1`
- `tcp.flags.ack == 1`
- `tcp.analysis.retransmission`
- `ip.addr == [IP_ADDRESS]`

## 5. Key Learnings
- Practical understanding of network protocols.
- DNS query and response analysis.
- DHCP IP address allocation process.
- TCP connection establishment and flag analysis.
- Identification of TCP retransmissions.
- Understanding Wireshark coloring rules.
- Practical knowledge of capture and display filters.
- Improved network traffic analysis and troubleshooting skills.

## 6. Conclusion
Through this project, I gained hands-on experience in network packet capturing, protocol analysis, and TCP traffic investigation using Wireshark.

These practical exercises helped strengthen my networking fundamentals and provided a foundation for SOC operations, network monitoring, and security investigation.

## 7. Screenshots
Screenshots of packet captures, protocol analysis, TCP handshake, retransmissions, coloring rules, and applied filters are included in the screenshots folder.
