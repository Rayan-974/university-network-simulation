Here is the corrected and fully formatted markdown version of your \*\*Cisco Packet Tracer\*\* network design project.



The device configuration highlights, project repository mapping lists, and execution steps have been cleanly separated with proper headers and syntax-highlighted code blocks to ensure it renders flawlessly on GitHub.



\---



```markdown

\# 🏫 UniNet — Enterprise Dual-Campus University Network Architecture



\[cite\_start]An enterprise-grade dual-campus network architecture designed and simulated natively within \*\*Cisco Packet Tracer\*\*\[cite: 14]. \[cite\_start]The infrastructure maps out a complete high-availability environment for COMSATS University, seamlessly interconnecting a Main Campus and a remote Branch Campus using logical segmentation, dynamic routing fabrics, automated IP allocation schemes, and hardened edge security controls\[cite: 14].



\## 📋 Table of Contents

\- \[✨ Core Infrastructure Subsystems](#-core-infrastructure-subsystems)

\- \[🧱 Logical Topology \& VLAN Allocations](#-logical-topology--vlan-allocations)

\- \[🔄 Network Data Flow Blueprint](#-network-data-flow-blueprint)

\- \[🛠️ Device Configuration Highlights](#%EF%B8%8F-device-configuration-highlights)

\- \[📁 Project Repository Mapping](#-project-repository-mapping)

\- \[🔧 How to Run the Simulation](#-how-to-run-the-simulation)

\- \[🙋 Authors](#-authors)



\---



\## ✨ Core Infrastructure Subsystems



\* \[cite\_start]\*\*🌐 Multi-Campus Structural Routing:\*\* Merges two distinct geographic campus layouts via dynamic inter-domain path mapping policies\[cite: 14].

\* \[cite\_start]\*\*🛡️ Hardened Broadcast Domains (VLANs):\*\* Segregates administrative, departmental, and student endpoint matrixes to minimize blast radiuses and optimize traffic performance\[cite: 17].

\* \[cite\_start]\*\*⚡ Router-on-a-Stick Inter-VLAN Transit:\*\* Deploys virtual sub-interface subnets utilizing standard 802.1Q trunking caps to route isolated department assets securely\[cite: 19].

\* \[cite\_start]\*\*🎛️ Automated Infrastructure Pools:\*\* Configures core router-mapped DHCP pools to deliver dynamic stateful network assignments across admin floors\[cite: 20].

\* \[cite\_start]\*\*🔐 Layer-2 MAC Filtering \& Port Security:\*\* Hardens edge switches against physical sniffing loops and address exhaustion vectors using maximum MAC capacity ceilings and automated frame restriction traps\[cite: 23].

\* \[cite\_start]\*\*📟 Secure Shell (SSHv2) Node Management:\*\* Restricts remote administration lanes to encrypted cryptographically signed crypto-key access channels\[cite: 24].



\---



\## 🧱 Logical Topology \& VLAN Allocations



\[cite\_start]The infrastructure splits network nodes into a standard Class C layout (`192.168.0.0/24`) partitioned cleanly across logical campus segments\[cite: 64, 65]:



| Location | VLAN ID | Department Assignment | IP Subnet Mapping | Allocation Method |

| :--- | :--- | :--- | :--- | :--- |

| \*\*Main Campus (Bldg A)\*\* | `10` | \[cite\_start]Administrative Staff \[cite: 41] | \[cite\_start]`192.168.10.0/24` \[cite: 66] | \[cite\_start]\*\*Dynamic (DHCP Pool)\*\* \[cite: 20] |

| \*\*Main Campus (Bldg A)\*\* | `20` | \[cite\_start]Faculty of Business \[cite: 42] | \[cite\_start]`192.168.20.0/24` \[cite: 67] | Static / Manual |

| \*\*Main Campus (Bldg B)\*\* | `30` | \[cite\_start]Faculty of Computer Science \[cite: 43] | \[cite\_start]`192.168.30.0/24` \[cite: 68] | Static / Manual |

| \*\*Main Campus (Bldg B)\*\* | `40` | \[cite\_start]Civil Engineering Faculty \[cite: 44] | \[cite\_start]`192.168.40.0/24` \[cite: 69] | Static / Manual |

| \*\*Main Campus (Bldg C)\*\* | `50` | \[cite\_start]Computer Science Student Labs \[cite: 45] | \[cite\_start]`192.168.50.0/24` \[cite: 70] | Static / Manual |

| \*\*Main Campus (Bldg C)\*\* | `60` | \[cite\_start]IT Department \& Servers \[cite: 46] | \[cite\_start]`192.168.60.0/24` \[cite: 71] | \[cite\_start]Static Infrastructure \[cite: 128] |

| \*\*Branch Campus (Flr 1)\*\* | `70` | \[cite\_start]Computer Science Staff Node \[cite: 47] | \[cite\_start]`192.168.70.0/24` \[cite: 72] | Static / Manual |

| \*\*Branch Campus (Flr 2)\*\* | `80` | \[cite\_start]Computer Science Students Node \[cite: 48] | \[cite\_start]`192.168.80.0/24` \[cite: 73] | Static / Manual |



\---



\## 🔄 Network Data Flow Blueprint



```text

&#x20; \[ Campus Node (VLAN 10) ]                \[ External Cloud Core ]

&#x20;           │                                         ▲

&#x20;           \[cite\_start]▼                                         │ (Static Default Route) \[cite: 22]

&#x20; \[ Access Port (fa0/1) ]                             │

&#x20;           │                                         │

&#x20;           ▼                                         ▼

&#x20; \[ 802.1Q Dot1Q Trunk ] ────────────► \[ Core Router Node ]

&#x20; Encapsulated Virtual Frames                 │        ▲

&#x20;                                             \[cite\_start]│        │ (Internal Dynamic Routing) \[cite: 21]

&#x20;                                             ▼        ▼

&#x20;                                      \[cite\_start]\[ RIPv2 Routing Protocol ] \[cite: 21]

&#x20;                                     Exchanges Multi-Subnet Metrics



```



\---



\## 🛠️ Device Configuration Highlights



\### 1. VLAN Aggregation \& Access Mapping (Edge Switch)



```ios

Switch# configure terminal

Switch(config)# vlan 10

Switch(config-vlan)# name Admin-Staff

Switch(config-vlan)# interface range fa0/1 - 10

Switch(config-if-range)# switchport mode access

Switch(config-if-range)# switchport access vlan 10



```



\### 2. Router-on-a-Stick Sub-Interfaces (Gateway)



```ios

Router(config)# interface gigabitEthernet 0/0.10

Router(config-subif)# encapsulation dot1Q 10

Router(config-subif)# ip address 192.168.10.1 255.255.255.0



```



\### 3. Dynamic IP Pools Configuration (DHCP Engine)



```ios

Router(config)# ip dhcp pool Admin-Staff

Router(dhcp-config)# network 192.168.10.0 255.255.255.0

Router(dhcp-config)# default-router 192.168.10.1

Router(dhcp-config)# dns-server 8.8.8.8



```



\### 4. Dynamic Matrix Vector Routing (RIPv2 Engine)



```ios

Router(config)# router rip

Router(config-router)# version 2

Router(config-router)# network 192.168.10.0

Router(config-router)# network 192.168.20.0



```



\---



\## 📁 Project Repository Mapping



```text

├── final project cn.pkt      # Master Cisco Packet Tracer Network Topology Simulation file

├── .gitignore                # Excludes temporary localized packet tracer lock arrays

└── README.md                 # Complete infrastructure design presentation and breakdown



```



\---



\## 🔧 How to Run the Simulation



\* \*\*Software Prerequisites:\*\* Ensure you have \*\*Cisco Packet Tracer\*\* installed (v8.0 or later recommended).

\* \*\*Launch Architecture:\*\* Open \*\*`final project cn.pkt`\*\* directly to launch the simulation topology canvas.

\* \*\*Execution Convergence:\*\* Wait roughly 30-45 seconds for Spanning Tree Protocol (STP) and routing loops to fully converge (all node indicators turn from amber to solid green).

\* \*\*Validation Test:\*\* \* Open an Administrative PC in Building A, access the Desktop tab, and confirm that an IP address has been successfully leased via \*\*DHCP\*\*.

\* Run a network ping trace in the workstation CLI prompt (`ping 192.168.60.10`) to verify stable inter-VLAN data transmissions.







\---



\## 🙋 Authors



&#x20;\*\*Rayan Ahmer\*\* 



\---



⭐ Star this repository if you found it helpful!



