# Network-traffic-capture-and-analysis-with-Wireshark
## AIM:
To capture and analyze network traffic using Wireshark in order to observe protocols, packets, and potential anomalies.
## Requirements:
- **Hardware:**
    - Computer with internet access
    - Network adapter (Ethernet/Wi-Fi)
- **Software:**
    - Wireshark (latest stable version)
    - Sample PCAP files (optional for offline analysis)
## Architecture:
```mermaid
flowchart TD
    A[Network Interface Card] --> B[Wireshark Packet Capture Engine]
    B --> C[Packet Decoder & Protocol Analyzer]
    C --> D[Packet Display & Filtering Interface]
    D --> E[Investigator Analyzes Network Data]
    E --> F[Findings: IPs, Ports, Protocols, Anomalies]
```
## DESIGN STEPS:
### Step 1:
Install Wireshark on the system.

### Step 2:
Launch Wireshark and select the network interface (Ethernet/Wi-Fi).

### Step 3:
Start the capture, apply filters (like http, tcp, ip.addr == x.x.x.x) to analyze specific traffic, and stop the capture after observing relevant data.
### Step 4:
**Analyze traffic to identify:**
  - Source & Destination IP addresses
  - Protocols (HTTP, DNS, TCP, UDP, etc.)
  - Suspicious activities (e.g., unusual ports, repeated requests).
## PROGRAM:
Wireshark Packet Capture and Filter Usage

## OUTPUT:
Captured Packets with Protocol Analysis and Detailed Packet Info

#### IMG1:
<img width="1920" height="1140" alt="Screenshot 2026-11-30 122623" src="https://github.com/user-attachments/assets/d3d8665b-5661-4f47-8e66-927bc6732c27" />

#### IMG2:
<img width="1920" height="1140" alt="Screenshot 2026-11-30 122946" src="https://github.com/user-attachments/assets/4625296d-ac07-46e2-b977-bea8ed5227c3" />

#### IMG3:
<img width="1920" height="1140" alt="Screenshot 2026-11-30 122956" src="https://github.com/user-attachments/assets/7720c30c-acac-4512-99c6-e034a3a6a33e" />

#### IMG4:
<img width="1920" height="1140" alt="Screenshot 2026-11-30 123041" src="https://github.com/user-attachments/assets/1856c148-492f-43be-84b1-32ceea3f487b" />

## RESULT:
Network traffic was successfully captured and analyzed using Wireshark.
