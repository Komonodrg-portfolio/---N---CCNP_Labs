### [Cybersecurity](https://github.com/Komonodrg-portfolio/Cybersecurity) | [Networking](https://github.com/Komonodrg-portfolio/Networking) | [Data Science (AI)](https://github.com/Komonodrg-portfolio/AI) | [Media Creation](https://github.com/Komonodrg-portfolio/MediaCreation) | [Mission](https://github.com/Komonodrg-portfolio/Mission/)

---
---

# 🌐 CCNP Labs (Encore 350-401)

This repo project demonstrates my self study prep of CCNP comptetencies using **EVE-NG (Emulated Virtual Environment Next Generation)** in preperation for certification acquisition. It showcases that not alot of financial resourcs are needed in order to pursue your education goals in becoming a competent CCNP level Network Engineer.   With a labtop of 16GB  (recommended) of ram, this platform allows training from anywhere in the world.

---

## 📌 Goals
To illustrate a cost effective platform to  allow for the practice and self study in Network Engineering via providing the ability to:

- Design and emulate a complex network topology
- Practice configuration of Cisco routers, Layer 2/3 switches, and firewalls
- Test routing protocols (OSPF, EIGRP, BGP)
- Implement VLANs and inter-VLAN routing
- Simulate internet connectivity with NAT/PAT
- Prepare for CCNA/CCNP certification as well as network automation

---

## 🧰 Tools & Technologies

| Tool       | Purpose                              |
|------------|--------------------------------------|
| EVE-NG     | Network Emulation Platform           |
| Cisco IOU / Dynamips | Router & Switch Emulation         |
| SD-WAN    | Overlay network implementation over core underlay routing          |
| Linux  / Windows VMs  | Host Simulation and network automation                     |
| Wireshark  | Packet Capture and Analysis          |

---

## ⚙️ Prerequisites

Please view my [EVE-NG setup tutorial](https://github.com/Komonodrg-portfolio/---N---Home_Lab_Networking) for lab environment setup. <br> 

For L3 (Router) and L2 (Switch) files, there are 2 main flavors commonly used:
- IOL (contains less features, but requires less system resources to run allowing more nodes to run successfully)
- vIOS (more feature rich, requiring more system resources to run)

<details>
 <summary><h4>a)  IOL Image Setup</h4></summary>
  <br> 
 
```
Place IOL image files on EVE-NG in folder /opt/unetlab/addons/iol/bin folder location 
  └─ Also place license generation file.py in same folder
  └─ Change execution permission on the file via: sudo chmod +x <filename>
  └─ 1) Copy License information generated
  └─ 2) Paste contents into iourc file you'll create via: nano -c iourc > Ctrl + X > Enter to save
  └─ Fix permission via command:  /opt/unetlab/wrappers/unl_wrapper -a fixpermissions

IOL images should now run successfully after starting and able to console into
```
<p float="center">
  <img src="images/IOL1.png" width="325" />
  <img src="images/IOL2.png" width="325" />
  <img src="images/IOL3.png" width="345" />

</details>
<details>
 <summary><h4>b) vIOS Image Setup </h4></summary>
 
  ```
Place vIOS image files in folders on EVE-NG in folder /opt/unetlab/addons/qemu folder location
   └─ For L2 switch, make sure folder is named: viosl2-<foldername choice>
   └─ For L2 router, make sure folder is named: vios-<foldername choice>
   └─ Fix permission via command:  /opt/unetlab/wrappers/unl_wrapper -a fixpermissions

vIOS images should now run successfully after starting and able to console into
```
<p float="center">
  <img src="images/vIOS1.png" width="400" /><img src="images/vIOS2.png" width="400" />

</details> 
<details>
 <summary><h4>c) Alternative methods to console into lab devices</h4></summary>
  <br> 
  
If you are looking for alternative variations for logging into router/switch consoles or graphical gui devices, please follow [these steps](https://chatgpt.com/s/t_69005aadc8248191a1464a2e8028066a) and feel free dig deeper for more custom configurations to suit your preferences.
 
</details> 

<h2>🪂 <em>"One Man's Thoughts..."</em></h2>
<em>After a decade+ of studying, labbing, and extensive note taking in my Network Engineering Journey, I felt it was a good idea to get alot of knowledge and theory down in a practical manner for project presentation.  Though I still refer  alot to the notes of yesteryear contained in my lengthy Onenote gathering...whew, you'll see from the screenshot that it gets a bit much to navigate through:<br>
<br>
<p float="center">
  <img src="images/Onenote.png" width="900" />
<br>

Learning is a lifelong journey and we all go about it in our own way.  I've always been a self starter, constantly seeking and pushing towards non-conventional methods for obtaining the knowledge I know I needed to get to where I wanted trajectory of my life to go.  Has the trial and error always gone as planned - ABSOLUTELY NOT... but it's the spice of life that keeps things interesting and builds resolve to just keep going after picking yourself up, dusting yourself off, and shaking off the disapointments and setbacks.  This CCNP Lab repo, I hope, will show my resolve to constantly get better, even if revisiting the chapters of my professional journey in Networking seems a bit combersome at times.<br>
<br>
Big shout out to the pioneers who shaped my educational yesteryear; from the countless  CBT Nugget series videos and Kevin Wallace - who personally explained networking to me in an easy, digestable format that allowed this free thinker to finally make sense of the Networking jumble.  Salute.

<br>Colleagues, Onward.</em><br> 

---

## 🧪 LABS

<details>
<summary><h3> BGP </h3></summary>

 The aim for this section is to showcase configuration and verification of BGP topics.  High level, theoretical knowledge on the BGP routing protocol can be found [here](https://chatgpt.com/s/t_6b3190edcb6c81919586d3fa9feb45b6). 
 <br> 

### BGP Labs

- [LAB 1: BGP Route Propagation](#lab-1-bgp-route-propagation)
- [LAB 2: BGP Disable Connected Check](#lab-2-bgp-disable-connected-check)
- [LAB 3: BGP Multihop](#lab-3-bgp-multihop)
- [LAB 4: BGP Weight Attribute](#lab-4-bgp-weight-attribute)

 ### BGP Configuration Commands:

| Commands | Summary |
|------------|--------------------------------------|
| `router bgp 65001` | Enable BGP and enter BGP configuration mode for AS 65001 |
| `bgp router-id 1.1.1.1` | Manually configure the BGP router ID |
| `neighbor 10.0.12.2 remote-as 65002` | Configure an external BGP (eBGP) neighbor |
| `neighbor 10.0.12.2 remote-as 65001` | Configure an internal BGP (iBGP) neighbor |
| `network 192.168.1.0 mask 255.255.255.0` | Advertise a network with an exact match in the routing table |
| `neighbor 10.0.12.2 description R2` | Configure a description for the BGP neighbor |
| `neighbor 10.0.12.2 next-hop-self` | Set the local router as the next hop for routes advertised to the neighbor |
| `neighbor 10.0.12.2 update-source Loopback0` | Use the loopback interface as the source of the BGP session |
| `neighbor 10.0.12.2 shutdown` | Administratively disable the BGP neighbor |
| `no neighbor 10.0.12.2 shutdown` | Administratively enable the BGP neighbor |
| `neighbor 10.0.12.2 timers 30 90` | Configure BGP keepalive and hold timers |
| `address-family ipv4 unicast` | Enter IPv4 unicast address-family configuration mode |
| `neighbor 10.0.12.2 activate` | Activate the neighbor under the address family |
| `exit-address-family` | Exit address-family configuration mode |

### BGP Verification and Troubleshooting Commands:

| Commands | Summary |
|------------|--------------------------------------|
| `show ip bgp summary` | Show BGP neighbors, session states, uptime, and received prefix counts |
| `show ip bgp neighbors` | Show detailed BGP neighbor and session information |
| `show ip bgp neighbors 10.0.12.2` | Show detailed information for a specific BGP neighbor |
| `show ip bgp` | Show the BGP routing table and available paths |
| `show ip bgp 192.168.1.0` | Show detailed BGP routing information for a specific prefix |
| `show ip bgp neighbors 10.0.12.2 advertised-routes` | Show routes advertised to a specific BGP neighbor |
| `show ip bgp neighbors 10.0.12.2 routes` | Show accepted BGP routes learned from a specific neighbor |
| `show ip route bgp` | Show BGP routes installed in the IP routing table |
| `show ip route 10.0.12.2` | Verify routing reachability to the BGP neighbor |
| `show ip protocols` | Show configured routing protocols and associated settings |
| `show ip interface brief` | Verify interface IP addresses and operational status |
| `show running-config \| section router bgp` | Display the current BGP configuration |
| `show tcp brief` | Verify TCP connections, including BGP sessions on TCP port 179 |
| `clear ip bgp 10.0.12.2` | Reset a specific BGP neighbor session |
| `clear ip bgp 10.0.12.2 soft in` | Perform a soft inbound BGP refresh |
| `clear ip bgp 10.0.12.2 soft out` | Reprocess outbound BGP advertisements |
| `clear ip bgp *` | Reset all BGP neighbor sessions |

## LAB 1: BGP Route Propagation

### Topology:

<p float="center">
  <img src="images/BGP-Routes-GH.png" width="1000" /><br>

### Requirements: 

1) Establish BGP neighbor peering between R1 and R2
2) Advertise connected LAN segments between R1 to R2
3) Advertise non-connected LAN segments between R1 and R2
4) Verify BGP neighbor adjacency and routing tables on R1 and R
   - show ip bgp summary
   - show ip bgp neighbors
   - show ip bgp
   - show ip route

  <details>
  <summary><h3> Verification: </h3></summary>

  </details>

  <details>
  <summary><h3> Configurations: </h3></summary>
  </details>
  
  [↑ Back to BGP Labs](#bgp-labs)

## LAB 2: BGP Disable Connected Check

### Topology:

<p float="center">
  <img src="images/BGP-Disable-Connected-Check-GH.png" width="1000" /><br>

### Requirements: 

1) Configure BGP peering from R1 to R2
2) Advertise connected subnets and loopback interface between R1 to R2
3) Enable disasble-connected-check on R1
4) Configure update-source loopback on R1
5) Configure a static route on R1 to loopback interface on R2
6) Configure BGP peering from R2 to R1
7) Advertise connected subnets and loopback interface between R2 to R1
8) Enable disasble-connected-check on R2
9) Configure update-source loopback on R2
10) Configure a static route on R2 to loopback interface on R1
11) Verify BGP neighbor adjacency and routing tables on R1 and R2
   - show ip bgp summary
   - show ip bgp neighbors 192.168.255.2
   - show ip bgp
   - show ip route

  <details>
  <summary><h3> Verification: </h3></summary>

  </details>

  <details>
  <summary><h3> Configurations: </h3></summary>
  </details>

  [↑ Back to BGP Labs](#bgp-labs)

## LAB 3: BGP Multihop

### Topology:

<p float="center">
  <img src="images/BGP-Multihop-GH.png" width="1000" /><br>

### Requirements: 

1) Configure BGP peering from R1 to R3 with ebgp multihop
2) Enable source peering between loopback interfaces of R1 and R3
3) Advertise conneced LAN and WAN subnets between R1 and R3
4) Verify BGP neighbor adjacency, ebgp multihop, and routing tables.
   - show ip bgp summary
   - show ip bgp neighbors 
   - show ip bgp
   - ping

  <details>
  <summary><h3> Verification: </h3></summary>

  </details>

  <details>
  <summary><h3> Configurations: </h3></summary>
  </details>

  [↑ Back to BGP Labs](#bgp-labs)

## LAB 4: BGP Weight Attribute

### Topology:

<p float="center">
  <img src="images/BGP-Weight-Attribute-GH.png" width="1000" /><br>

### Requirements: 

1) Verify packet forwarding from R1 is via R2 since it has a lower router ID than R3
2) Configure weight 200 with neighbor command on R1 to prefer 
3) Configure weight 300 with a route map on R4 to prefer R3 reverse path to LAN-1
4) Verify BGP forwarding path selection on R1 and R4 betweeen LAN-1 and LAN-2
   - traceroute 172.16.2.1
   - show ip bgp  
   - show ip bgp 172.16.2.0

  <details>
  <summary><h3> Verification: </h3></summary>

  </details>

  <details>
  <summary><h3> Configurations: </h3></summary>

  </details>

  [↑ Back to BGP Labs](#bgp-labs)
 
</details>

 

<details>
<summary><h3> OSPF </h3></summary>

The aim for this lab is to showcase configuration and OSPF verification.  Theoretical knowledge on the OSPF routing protocol can be found [here](https://chatgpt.com/s/t_6b32ab3d972c81919ae1a00ca487170a). 

### OSPF Labs

- [LAB 1: OSPF Multi-Area](#lab-1-ospf-multi-area)
- [LAB 2: OSPF Reference Bandwidth](#lab-2-ospf-reference-bandwidth)
- [LAB 3: OSPF Route Summarization](#lab-3-ospf-route-summarization)
- [LAB 4: OSPF Network Type](#lab-4-ospf-network-type)
- [LAB 5: OSPF Designated Router](#lab-5-ospf-designated-router)
- [LAB 6: OSPF Area Types](#lab-6-ospf-area-types)
- [LAB 7: OSPF Virtual Link](#lab-7-virtual-link)
  
### OSPF Configuration Commands:

| Commands | Summary |
|------------|--------------------------------------|
| `router ospf 1` | Enable OSPF and enter configuration mode for process ID 1 |
| `router-id 1.1.1.1` | Manually configure the OSPF router ID |
| `network 10.0.12.0 0.0.0.3 area 0` | Enable OSPF on matching interfaces in Area 0 |
| `network 192.168.1.0 0.0.0.255 area 1` | Enable OSPF on matching interfaces in Area 1 |
| `passive-interface GigabitEthernet0/0` | Advertise the connected network without forming OSPF neighbors on the interface |
| `passive-interface default` | Configure all OSPF interfaces as passive by default |
| `no passive-interface GigabitEthernet0/1` | Allow OSPF neighbor formation on the specified interface |
| `default-information originate` | Advertise a default route into OSPF when one exists in the routing table |
| `default-information originate always` | Advertise a default route regardless of its presence in the routing table |
| `auto-cost reference-bandwidth 100000` | Set the OSPF reference bandwidth to 100,000 Mbps |
| `distance ospf intra-area 110 inter-area 110 external 110` | Configure administrative distances for OSPF route types |
| `area 1 stub` | Configure Area 1 as a stub area |
| `area 1 stub no-summary` | Configure Area 1 as a totally stubby area on the ABR |
| `area 1 nssa` | Configure Area 1 as a Not-So-Stubby Area (NSSA) |
| `area 1 nssa no-summary` | Configure Area 1 as a totally NSSA on the ABR |
| `area 1 range 192.168.0.0 255.255.252.0` | Summarize inter-area routes on an ABR |
| `summary-address 172.16.0.0 255.255.0.0` | Summarize redistributed external routes on an ASBR |
| `redistribute static subnets` | Redistribute static routes into OSPF |
| `redistribute connected subnets` | Redistribute connected routes into OSPF |
| `redistribute eigrp 100 subnets` | Redistribute EIGRP routes into OSPF |
| `area 1 virtual-link 2.2.2.2` | Configure a virtual link through Area 1 to the specified ABR |
| `ip ospf 1 area 0` | Enable OSPF process 1 on an interface in Area 0 |
| `ip ospf cost 10` | Manually configure the OSPF interface cost |
| `ip ospf priority 255` | Configure the highest DR/BDR election priority |
| `ip ospf priority 0` | Prevent the interface from participating in DR/BDR elections |
| `ip ospf network point-to-point` | Configure the OSPF network type as point-to-point |
| `ip ospf network broadcast` | Configure the OSPF network type as broadcast |
| `ip ospf network non-broadcast` | Configure the OSPF network type as NBMA |
| `ip ospf network point-to-multipoint` | Configure the OSPF network type as point-to-multipoint |
| `ip ospf hello-interval 10` | Configure the OSPF Hello interval to 10 seconds |
| `ip ospf dead-interval 40` | Configure the OSPF Dead interval to 40 seconds |
| `ip ospf authentication message-digest` | Enable MD5 authentication on the OSPF interface |
| `ip ospf message-digest-key 1 md5 <key>` | Configure the OSPF MD5 authentication key |

### OSPF Verification and Troubleshooting Commands:

| Commands | Summary |
|------------|--------------------------------------|
| `show ip ospf` | Show OSPF process information, router ID, areas, and SPF statistics |
| `show ip ospf 1` | Show detailed information for OSPF process 1 |
| `show ip ospf neighbor` | Show OSPF neighbors, adjacency states, priorities, and dead timers |
| `show ip ospf neighbor detail` | Show detailed OSPF neighbor and adjacency information |
| `show ip ospf interface` | Show OSPF-enabled interfaces and associated parameters |
| `show ip ospf interface brief` | Show a summary of OSPF interfaces, areas, costs, and neighbor counts |
| `show ip ospf interface GigabitEthernet0/1` | Show detailed OSPF information for a specific interface |
| `show ip ospf database` | Show the OSPF Link-State Database (LSDB) |
| `show ip ospf database router` | Show Type 1 Router LSAs |
| `show ip ospf database network` | Show Type 2 Network LSAs |
| `show ip ospf database summary` | Show Type 3 Summary LSAs |
| `show ip ospf database asbr-summary` | Show Type 4 ASBR Summary LSAs |
| `show ip ospf database external` | Show Type 5 External LSAs |
| `show ip ospf database nssa-external` | Show Type 7 NSSA External LSAs |
| `show ip ospf database router 1.1.1.1` | Show the Router LSA for a specific OSPF router |
| `show ip ospf border-routers` | Show internal OSPF routing information to ABRs and ASBRs |
| `show ip ospf virtual-links` | Show OSPF virtual link status and parameters |
| `show ip route ospf` | Show OSPF routes installed in the IP routing table |
| `show ip route 192.168.1.0` | Show routing information for a specific destination network |
| `show ip protocols` | Show configured routing protocols, networks, and redistribution settings |
| `show ip interface brief` | Verify interface IP addresses and operational status |
| `show running-config \| section router ospf` | Display the current OSPF process configuration |
| `show running-config interface GigabitEthernet0/1` | Display interface configuration and OSPF settings |
| `show ip ospf traffic` | Show OSPF packet statistics (platform dependent) |
| `debug ip ospf adj` | Troubleshoot OSPF adjacency formation |
| `debug ip ospf hello` | Monitor OSPF Hello packet activity |
| `debug ip ospf events` | Monitor OSPF protocol events |
| `debug ip ospf packet` | Monitor OSPF packet activity |
| `debug ip ospf spf` | Monitor OSPF SPF calculations |
| `undebug all` | Disable all active debugging |
| `clear ip ospf process` | Restart OSPF processes and rebuild adjacencies |
| `clear ip ospf 1 process` | Restart OSPF process 1 |

## LAB 1: OSPF Multi-Area

### Topology:

<p float="center">
  <img src="images/OSFP-Multi-Area-GH.png" width="1000" /><br>

 ### Requirements:

1) Enable OSPF on all R1, R2, R3, INET-1 interfaces with interface method
2) Configure passive interfaces on LAN Segments and loopbacks
3) Enable OSPF on Remote-1 and Remote-2 interfaces with global method
4) Advertise all LAN segments, WAN connected subnets, and loopbacks
5) Advertise default route from INET-1 to downstream routers for internet access
6) Verify lab configuration and OSPF routing tables
 - show ip ospf neighbor (R1, INET-1, R3)
 - show ip route ospf (R1, INET-1, R3)
 - show ip protocols (R1)
 - show ip ospf interface (R1, INET-1, Remote-1)
 - ping (LAN-2, ISP, Remote-1)
 
<details>
  <summary><h3> Verification: </h3></summary>

Will take a look at OSPF learned networks and checks only from INET-1 perspective here & verify Pings - proving connectivity... all other verification checks from lab requirements successful ✔️.

<p float="center">
  <img src="images/1.OSPFv2-1.png" width="500" />
  <img src="images/1.OSPFv2-2.png" width="500" />
</details>

<details>
  <summary><h3> Configurations: </h3></summary>

R1:
 
  ```
hostname R1

interface Loopback0
 description Management Interface
 ip address 192.168.255.1 255.255.255.255
 ip ospf 1 area 0

interface Ethernet0/0
 description link to R2 router
 ip address 192.168.1.2 255.255.255.252
 ip ospf 1 area 1
 duplex auto
 speed auto
 media-type rj45

interface Ethernet0/1
 description link to INET-1 router
 ip address 192.168.1.9 255.255.255.252
 ip ospf 1 area 0
 duplex auto
 speed auto
 media-type rj45

interface Ethernet0/2
 description link to R3 router
 ip address 192.168.1.5 255.255.255.252
 ip ospf 1 area 0
 duplex auto
 speed auto
 media-type rj45

router ospf 1
 passive-interface Loopback0
```
R2:
```
hostname R2

interface Loopback0
 description Management Interface
 ip address 192.168.255.2 255.255.255.255
 ip ospf 1 area 1

interface Ethernet0/0
 description link to R1 router
 ip address 192.168.1.1 255.255.255.252
 ip ospf 1 area 1
 duplex auto
 speed auto
 media-type rj45

interface Ethernet0/1
 description LAN (172.16.1.0/24)
 ip address 172.16.1.254 255.255.255.0
 ip ospf 1 area 1
 duplex auto
 speed auto
 media-type rj45

router ospf 1
 passive-interface default
 no passive-interface Ethernet0/0
```
R3:
```
hostname R3

interface Loopback0
 description Management Interface
 ip address 192.168.255.3 255.255.255.255
 ip ospf 1 area 0

interface Ethernet0/0
 description link to R1 router
 ip address 192.168.1.6 255.255.255.252
 ip ospf 1 area 0
 duplex auto
 speed auto
 media-type rj45

interface Ethernet0/1
 description link to INET-1 router
 ip address 192.168.1.13 255.255.255.252
 ip ospf 1 area 0
 duplex auto
 speed auto
 media-type rj45

interface Ethernet0/2
 description link to Remote-1
 ip address 192.168.1.17 255.255.255.252
 ip ospf 1 area 2
 duplex auto
 speed auto
 media-type rj45

router ospf 1
 passive-interface Loopback0
```
INET-1:
```
hostname INET-1

interface Loopback0
 description Management Interface
 ip address 192.168.255.4 255.255.255.255
 ip ospf 1 area 0

interface Ethernet0/0
 description link to R1 router
 ip address 192.168.1.10 255.255.255.252
 ip ospf 1 area 0
 duplex auto
 speed auto
 media-type rj45

interface Ethernet0/1
 description link to R3 router
 ip address 192.168.1.14 255.255.255.252
 ip ospf 1 area 0
 duplex auto
 speed auto
 media-type rj45

interface Ethernet0/2
 description link to ISP router
 ip address 172.33.1.1 255.255.255.252
 duplex auto
 speed auto
 media-type rj45

interface Ethernet0/3
 description link to Remote-2 router
 ip address 192.168.1.21 255.255.255.252
 ip ospf 1 area 3
 duplex auto
 speed auto
 media-type rj45

router ospf 1
 passive-interface Ethernet0/2
 passive-interface Loopback0
 default-information originate

ip route 0.0.0.0 0.0.0.0 172.33.1.2
```
Remote-1:
```
hostname Remote-1

no logging console

vtp mode transparent

spanning-tree mode rapid-pvst

vlan 10-12 

interface Loopback0
 description Management Interface
 ip address 192.168.255.5 255.255.255.255

interface Ethernet0/1
 switchport access vlan 10
 switchport mode access
 media-type rj45
 negotiation auto

interface Ethernet0/2
 switchport access vlan 11
 switchport mode access
 media-type rj45
 negotiation auto
         
interface Ethernet0/3
 switchport access vlan 12
 switchport mode access
 media-type rj45
 negotiation auto

interface Ethernet0/0
 description link to R3 router
 no switchport
 ip address 192.168.1.18 255.255.255.252
 negotiation auto

interface Vlan10
 ip address 172.16.10.254 255.255.255.0

interface Vlan11
 ip address 172.16.11.254 255.255.255.0

interface Vlan12
 ip address 172.16.12.254 255.255.255.0
         
router ospf 1
 passive-interface Loopback0
 passive-interface Vlan10
 passive-interface Vlan11
 passive-interface Vlan12
 network 172.16.0.0 0.0.255.255 area 2
 network 192.168.1.16 0.0.0.3 area 2
 network 192.168.255.5 0.0.0.0 area 2
```
Remote-2:
```
hostname Remote-2

interface Loopback0
 description Management Interface
 ip address 192.168.255.6 255.255.255.255

interface Ethernet0/0
 description link to INET-1 router
 ip address 192.168.1.22 255.255.255.252
 duplex auto
 speed auto
 media-type rj45

interface Ethernet0/1
 description LAN (172.16.2.0/26)
 ip address 172.16.2.62 255.255.255.192
 duplex auto
 speed auto
 media-type rj45

router ospf 1
 passive-interface default
 no passive-interface Ethernet0/0
 network 172.16.2.0 0.0.0.63 area 3
 network 192.168.1.20 0.0.0.3 area 3
 network 192.168.255.6 0.0.0.0 area 3
```
ISP:
```
hostname ISP

interface Ethernet0/0
 description link to INET-1 router
 ip address 172.33.1.2 255.255.255.252
 duplex auto
 speed auto
 media-type rj45

ip route 0.0.0.0 0.0.0.0 172.33.1.1
```
No Shuts on all interfaces:
```
interface Ethernet0/0
 no shut
!
interface Ethernet0/1
 no shut
!
interface Ethernet0/2
 no shut
!
interface Ethernet0/3
 no shut
!
```
  </details>

 [↑ Back to OSPF Labs](#ospf-labs)

## LAB 2: OSPF Reference Bandwidth

### Topology:

<p float="center">
  <img src="images/OSPF-Reference-Bandwidth-GH.png" width="1000" /><br>

 ### Requirements:
 1) Reduce bandwidth on R1-DC-1 link and R2-R3 link
 2) Enable OSPF on all reouter interfaces with global method
 3) Configure router-id manually on all routers
 4) Configure all loopback interfaces as passive
 5) Configure OSPF reference bandwidth of 100 for routing domain
 6) Verify lab configuration and OSPF routing tables
    - show ip ospf
    - show ip ospf interface (R1, R2)
    - show ip route (R1)
    - show ip route ospf (R1)
      
  <details>
  <summary><h3> Verification: </h3></summary>
  </details>

  <details>
  <summary><h3> Configurations: </h3></summary>
  </details>

   [↑ Back to OSPF Labs](#ospf-labs)

 ## LAB 3: OSPF Route Summarization 

### Topology:

<p float="center">
  <img src="images/OSPF-Route-Summary-GH.png" width="1000" /><br>

 ### Requirements:
 1) Simulate LAN segments with Loopback interfaces on R1 and R5
 2) Configure OSPF point-to-point network type on all Loopbacks
 3) Configure router-id manually on all routers based on addressing shown
 4) Enable passive interfaces on all LAN segments and Loopbacks
 5) Advertise LAN/WAN connected subnets and loopbacks with global method
 6) Summarize all LAN subnets connected to R1 into OSPF routing domain
 7) Summarize all LAN subnets connected to R5 into OSPF routing domain
 8) Verify OSPF route summarization on R2, R3, R4
    - show ip ospf
    - show ip ospf database (R3)
      
  <details>
  <summary><h3> Verification: </h3></summary>
  </details>

  <details>
  <summary><h3> Configurations: </h3></summary>
  </details>

  [↑ Back to OSPF Labs](#ospf-labs)

 ## LAB 4: OSPF Network Type 

### Topology:

<p float="center">
  <img src="images/OSPF-Network-Type-GH.png" width="1000" /><br>

 ### Requirements:
 1) Configure OSPF point-to-point network type on all router interfaces except loopbacks
 2) Configure OSPF hello timer as 1 second and dead timer to 4 seconds on all router interfaces
 3) Verify OSPF neighbor adjacency, operatoin network type, and routing tables from SW-1 and R4
    - show ip ospf neighbor
    - show ip ospf interface brief
    - show ip ospf interface
    - sh ip route ospf

* OSPF adds a cost of loopback interface (1) to cumulaitve cost metric of route
      
  <details>
  <summary><h3> Verification: </h3></summary>

  </details>

  <details>
  <summary><h3> Configurations: </h3></summary>
  </details>

  [↑ Back to OSPF Labs](#ospf-labs)

  ## LAB 5: OSPF Designated Router 

### Topology:

<p float="center">
  <img src="images/OSFP-Designated-Router-GH.png" width="1000" /><br>

 ### Requirements:
 1) Verify the current degsignated rotuer assigned for network
 2) Assign e0/0-4 on SW-1 to VLAN 10
 3) Modify OSPF priority value to 100 on R1 interface Fa0/0
    - show vlan brief
    - show ip ospf neighbor
    - show ip ospf interface
    - show ip route ospf

* Clear ip ospf process to enable new designated router election
      
  <details>
  <summary><h3> Verification: </h3></summary>
  </details>

  <details>
  <summary><h3> Configurations: </h3></summary>
  </details>

  [↑ Back to OSPF Labs](#ospf-labs)

 ## LAB 6: OSPF Area Types 

### Topology:

<p float="center">
  <img src="images/OSPF-Area-Types-GH.png" width="1000" /><br>

 ### Requirements:
 1) Configure all routers with OSPF global method
 2) Configure Area 3 as a Stub network
 3) Configure Area 1 as a Normal network
 4) Configure backbone Area between ABR-2 an ABR-1
 5) Configure Area 100 as Not-So-Stubby area (NSSA)
 6) Configure Area 2 as a Totally Stubby area
 7) Advertise LAN/WAN connected subnets and loopbacks within OSPF
 8) Configure EXT with EIGRP subnets to OSPF routing domain
 9) Redistribute EIGRP subnets to OSPF routing domain
 10) Verify OSPF adjacencies, area type, and routing tables
      
  <details>
  <summary><h3> Verification: </h3></summary>
  </details>

  <details>
  <summary><h3> Configurations: </h3></summary>
  </details>

  [↑ Back to OSPF Labs](#ospf-labs)
 ## LAB 7: Virtual Link 

### Topology:

<p float="center">
  <img src="images/OSPF-Virtual-Link-GH.png" width="1000" /><br>

 ### Requirements:
 1) Configure an OSPF virtual linik between R2 and R3
 2) Verify OSPF adjacency, virtual link, and routing tables
    - show ip ospf virtual-links
    - show ip ospf neighbor
    - show ip route ospf
      
  <details>
  <summary><h3> Verification: </h3></summary>
  </details>

  <details>
  <summary><h3> Configurations: </h3></summary>
  </details>

  [↑ Back to OSPF Labs](#ospf-labs)
 
</details>

<details>
<summary><h3> EIGRP </h3></summary>

 The aim for this section is to showcase configuration and verification of EIGRP topics.  High level, theoretcial knowledge on the EIGRP routing protocol can be found [here](https://chatgpt.com/s/t_6b35279e18b8819196fdd1f807727ab0). 
 <br> 

 ### A. EIGRP Configuration Commands:

| Commands | Summary |
|----------|---------|
| `router eigrp 100` | Enable EIGRP using autonomous system (AS) 100 |
| `eigrp router-id 1.1.1.1` | Manually configure the EIGRP router ID |
| `network 192.168.1.0 0.0.0.255` | Enable EIGRP on interfaces matching the network and wildcard mask |
| `network 10.1.1.0 0.0.0.3` | Enable EIGRP on interfaces within the specified /30 subnet |
| `passive-interface GigabitEthernet0/1` | Advertise the connected network without forming neighbor adjacencies |
| `passive-interface default` | Make all interfaces passive by default |
| `no passive-interface GigabitEthernet0/0` | Allow EIGRP neighbor adjacencies on the specified interface |
| `eigrp stub` | Configure the router as an EIGRP stub router |
| `eigrp stub connected summary` | Advertise connected and summary routes from a stub router |
| `eigrp stub connected static` | Advertise connected and redistributed static routes from a stub router |
| `variance 2` | Enable unequal-cost load balancing with a variance multiplier of 2 |
| `maximum-paths 4` | Set the maximum number of paths used for load balancing |
| `traffic-share balanced` | Load balance traffic proportionally across eligible paths |
| `metric weights 0 1 0 1 0 0` | Configure default EIGRP metric K-values |
| `redistribute static` | Redistribute static routes into EIGRP |
| `redistribute connected` | Redistribute connected routes into EIGRP |
| `default-metric 10000 100 255 1 1500` | Configure the default seed metric for redistributed routes |
| `ip bandwidth-percent eigrp 100 50` | Limit EIGRP to 50% of the configured interface bandwidth |
| `ip hello-interval eigrp 100 5` | Configure the EIGRP hello interval to 5 seconds |
| `ip hold-time eigrp 100 15` | Configure the EIGRP hold time to 15 seconds |
| `ip summary-address eigrp 100 192.168.0.0 255.255.252.0` | Manually summarize routes on an outgoing interface |
| `ip split-horizon eigrp 100` | Enable EIGRP split horizon on an interface |
| `no ip split-horizon eigrp 100` | Disable EIGRP split horizon on an interface |
| `no auto-summary` | Disable automatic classful summarization on older IOS versions |
| `auto-summary` | Enable automatic classful summarization on older IOS versions |

### B. EIGRP Verification and Troubleshooting Commands:

| Commands | Summary |
|----------|---------|
| `show ip eigrp neighbors` | Display EIGRP neighbors and operational status |
| `show ip eigrp neighbors detail` | Display detailed neighbor information, including uptime, timers and retransmissions |
| `show ip eigrp topology` | Display the EIGRP topology table, including successors and feasible successors |
| `show ip eigrp topology all-links` | Display all known EIGRP paths, including non-feasible paths |
| `show ip eigrp topology 192.168.1.0/24` | Display detailed topology information for a specific network |
| `show ip eigrp topology active` | Display routes currently undergoing DUAL route computation |
| `show ip eigrp topology zero-successors` | Display topology entries without an available successor |
| `show ip eigrp interfaces` | Display interfaces participating in EIGRP |
| `show ip eigrp interfaces detail` | Display detailed EIGRP interface information, timers and statistics |
| `show ip eigrp traffic` | Display EIGRP packet transmission and reception statistics |
| `show ip eigrp events` | Display the EIGRP event log |
| `show ip protocols` | Verify EIGRP AS numbers, K-values, network statements and passive interfaces |
| `show ip route eigrp` | Display EIGRP-learned routes in the routing table |
| `show ip route` | Display the complete IP routing table |
| `show ip route 192.168.1.0` | Display routing information for a specific destination |
| `show ip route \| include D` | Filter the routing table for EIGRP routes |
| `show ip route \| include D EX` | Filter the routing table for external EIGRP routes |
| `show ip route 0.0.0.0` | Verify the presence of a default route |
| `show ip interface brief` | Verify interface IP addressing and operational status |
| `show interfaces GigabitEthernet0/0` | Verify interface bandwidth, delay, errors and packet statistics |
| `show running-config \| section router eigrp` | Display the EIGRP routing process configuration |
| `show running-config interface GigabitEthernet0/0` | Display the configuration of a specific interface |
| `show logging` | Review system logs for EIGRP adjacency changes and errors |
| `clear ip eigrp neighbors` | Reset all EIGRP neighbor adjacencies |
| `clear ip eigrp neighbors 10.1.1.2` | Reset a specific EIGRP neighbor adjacency |
| `clear ip eigrp 100 neighbors` | Reset neighbor adjacencies for EIGRP AS 100 |
| `ping 192.168.1.1` | Verify IP connectivity to a destination |
| `traceroute 192.168.1.1` | Identify the forwarding path to a destination |
  <details>
 <summary><h3>1) EIGRP Multi-AS</h3></summary>

## Topology:

<p float="center">
  <img src="images/eigrp multi-as.png" width="1000" /><br>

 ## Requirements:

1) Enable EIGRP globally on all routers

2) Configure router id manually on all routers.
3) Advertise LAN segments, WAN connected subnets and loopbacks
4) Enable passive interface for LAN segments and loopbacks
5) Do not redistribute routes between AS 100 and AS 200
6) Verify EIGRP neighbor adjacenty and routing tables
   - show ip eigrp neighbors
   - show ip route eigrp
   - show ip route (R4)
7) Redistribute eigrp (as number) for advertising between EIGRP AS's 
 
 

 </details>

</details>  

<details>
 <summary><h3>1) EIGRP Multi-AS</h3></summary>

1) Enable EIGRP globally on all routers

2) Configure router id manually on all routers.
3) Advertise LAN segments, WAN connected subnets and loopbacks
4) Enable passive interface for LAN segments and loopbacks
5) Do not redistribute routes between AS 100 and AS 200
6) Verify EIGRP neighbor adjacenty and routing tables
   - show ip eigrp neighbors
   - show ip route eigrp
   - show ip route (R4)
7) Redistribute eigrp (as number) for advertising between EIGRP AS's 
 
 

 </details>

</details>  
<details>
<summary><h3> Lab 1: BGP Route Propagation </h3></summary>
===================================


<details>
 <summary><h3>1) OSPFv2 Multi Area</h3></summary>
  <br> 

The aim for this lab is to showcase configuration and OSPF verification.  Theoretcial knowledge on the OSPF routing protocol can be found [here](https://www.cisconetsolutions.com/ospf-routing-protocol-deep-dive/). 
  

## Topology:
<p float="center">
  <img src="images/1.OSPFv2.png" width="950" /><br>

## Requirements:

1) Enable OSPF on all R1, R2, R3, INET-1 interfaces with interface method

2) Configure passive interfaces on LAN Segments and loopbacks

3) Enable OSPF on Remote-1 and Remote-2 interfaces with global method

4) Advertise all LAN segments, WAN connected subnets, and loopbacks

5) Advertise default route from INET-1 to downstream routers for internet access

6) Verify lab configuration and OSPF routing tables
 - show ip ospf neighbor (R1, INET-1, R3)
 - show ip route ospf (R1, INET-1, R3)
 - show ip protocols (R1)
 - show ip ospf interface (R1, INET-1, Remote-1)
 - ping (LAN-2, ISP, Remote-1)

## Verification:

Will take a look at OSPF learned networks and checks only from INET-1 perspective here & verify Pings - proving connectivity... all other verification checks from lab requirements successful ✔️.

<p float="center">
  <img src="images/1.OSPFv2-1.png" width="500" />
  <img src="images/1.OSPFv2-2.png" width="500" />

  ```
Show ip ospf neighbor
   └─ 1) Shows Management (loopback) addresses for directly connected neighbors

Show ip route ospf
   └─ 2) Show learned routes through OSPF, make note of Remote routes (172...) learned from summary route configured from Remote-1
   └─ 3) Also showing the point-to-point routes for interface IPs configured connecting OSPF participating routers
```

```
Show ip protocols
  └─ 1) Shows Management (loopback) addresses for INET-1 (192.168.255.4)
  └─ 2) Indicates INET-1 as both ABR and ASBR, also showing directly connected OSPF areas (0 & 3)
  └─ 3) Shows participating interfaces in Area 0
  └─ 4) Shows participating interfaces in Area 3
  └─ 5) Shows passive interfaces (interfaces where routes will not be advertised, but still run - reducing routing table overhead)
  └─ 6) Shows neighboring OSPF Participating routers
```
 <details>
  <summary><h3>Configurations </h3></summary>

 R1:
 
  ```
hostname R1

interface Loopback0
 description Management Interface
 ip address 192.168.255.1 255.255.255.255
 ip ospf 1 area 0

interface Ethernet0/0
 description link to R2 router
 ip address 192.168.1.2 255.255.255.252
 ip ospf 1 area 1
 duplex auto
 speed auto
 media-type rj45

interface Ethernet0/1
 description link to INET-1 router
 ip address 192.168.1.9 255.255.255.252
 ip ospf 1 area 0
 duplex auto
 speed auto
 media-type rj45

interface Ethernet0/2
 description link to R3 router
 ip address 192.168.1.5 255.255.255.252
 ip ospf 1 area 0
 duplex auto
 speed auto
 media-type rj45

router ospf 1
 passive-interface Loopback0
```
R2:
```
hostname R2

interface Loopback0
 description Management Interface
 ip address 192.168.255.2 255.255.255.255
 ip ospf 1 area 1

interface Ethernet0/0
 description link to R1 router
 ip address 192.168.1.1 255.255.255.252
 ip ospf 1 area 1
 duplex auto
 speed auto
 media-type rj45

interface Ethernet0/1
 description LAN (172.16.1.0/24)
 ip address 172.16.1.254 255.255.255.0
 ip ospf 1 area 1
 duplex auto
 speed auto
 media-type rj45

router ospf 1
 passive-interface default
 no passive-interface Ethernet0/0
```
R3:
```
hostname R3

interface Loopback0
 description Management Interface
 ip address 192.168.255.3 255.255.255.255
 ip ospf 1 area 0

interface Ethernet0/0
 description link to R1 router
 ip address 192.168.1.6 255.255.255.252
 ip ospf 1 area 0
 duplex auto
 speed auto
 media-type rj45

interface Ethernet0/1
 description link to INET-1 router
 ip address 192.168.1.13 255.255.255.252
 ip ospf 1 area 0
 duplex auto
 speed auto
 media-type rj45

interface Ethernet0/2
 description link to Remote-1
 ip address 192.168.1.17 255.255.255.252
 ip ospf 1 area 2
 duplex auto
 speed auto
 media-type rj45

router ospf 1
 passive-interface Loopback0
```
INET-1:
```
hostname INET-1

interface Loopback0
 description Management Interface
 ip address 192.168.255.4 255.255.255.255
 ip ospf 1 area 0

interface Ethernet0/0
 description link to R1 router
 ip address 192.168.1.10 255.255.255.252
 ip ospf 1 area 0
 duplex auto
 speed auto
 media-type rj45

interface Ethernet0/1
 description link to R3 router
 ip address 192.168.1.14 255.255.255.252
 ip ospf 1 area 0
 duplex auto
 speed auto
 media-type rj45

interface Ethernet0/2
 description link to ISP router
 ip address 172.33.1.1 255.255.255.252
 duplex auto
 speed auto
 media-type rj45

interface Ethernet0/3
 description link to Remote-2 router
 ip address 192.168.1.21 255.255.255.252
 ip ospf 1 area 3
 duplex auto
 speed auto
 media-type rj45

router ospf 1
 passive-interface Ethernet0/2
 passive-interface Loopback0
 default-information originate

ip route 0.0.0.0 0.0.0.0 172.33.1.2
```
Remote-1:
```
hostname Remote-1

no logging console

vtp mode transparent

spanning-tree mode rapid-pvst

vlan 10-12 

interface Loopback0
 description Management Interface
 ip address 192.168.255.5 255.255.255.255

interface Ethernet0/1
 switchport access vlan 10
 switchport mode access
 media-type rj45
 negotiation auto

interface Ethernet0/2
 switchport access vlan 11
 switchport mode access
 media-type rj45
 negotiation auto
         
interface Ethernet0/3
 switchport access vlan 12
 switchport mode access
 media-type rj45
 negotiation auto

interface Ethernet0/0
 description link to R3 router
 no switchport
 ip address 192.168.1.18 255.255.255.252
 negotiation auto

interface Vlan10
 ip address 172.16.10.254 255.255.255.0

interface Vlan11
 ip address 172.16.11.254 255.255.255.0

interface Vlan12
 ip address 172.16.12.254 255.255.255.0
         
router ospf 1
 passive-interface Loopback0
 passive-interface Vlan10
 passive-interface Vlan11
 passive-interface Vlan12
 network 172.16.0.0 0.0.255.255 area 2
 network 192.168.1.16 0.0.0.3 area 2
 network 192.168.255.5 0.0.0.0 area 2
```
Remote-2:
```
hostname Remote-2

interface Loopback0
 description Management Interface
 ip address 192.168.255.6 255.255.255.255

interface Ethernet0/0
 description link to INET-1 router
 ip address 192.168.1.22 255.255.255.252
 duplex auto
 speed auto
 media-type rj45

interface Ethernet0/1
 description LAN (172.16.2.0/26)
 ip address 172.16.2.62 255.255.255.192
 duplex auto
 speed auto
 media-type rj45

router ospf 1
 passive-interface default
 no passive-interface Ethernet0/0
 network 172.16.2.0 0.0.0.63 area 3
 network 192.168.1.20 0.0.0.3 area 3
 network 192.168.255.6 0.0.0.0 area 3
```
ISP:
```
hostname ISP

interface Ethernet0/0
 description link to INET-1 router
 ip address 172.33.1.2 255.255.255.252
 duplex auto
 speed auto
 media-type rj45

ip route 0.0.0.0 0.0.0.0 172.33.1.1
```
No Shuts on all interfaces:
```
interface Ethernet0/0
 no shut
!
interface Ethernet0/1
 no shut
!
interface Ethernet0/2
 no shut
!
interface Ethernet0/3
 no shut
!
```
 </details> 

</details> 

<details>
 <summary><h3>2) Switching Protocols </h3></summary>
  <br> 

The aim for this lab is to illustrate industry standard Switching practices at CCNP level, troubleshooting, and  verification.  Theoretcial knowledge on Switching can be found [here](https://chatgpt.com/s/t_69038587b53c81918e16455971cea5f5).  Please feel free to dive deeper into topics still a bit uncertain to you.

## 🧰  Technologies

| Tool       | Purpose                              |
|------------|--------------------------------------|
| root guard    | Allows downstream switches from becoming root bridge, err-disabling receiving port if higher bpdu recieved          |
| etherchannel | Allows for redundant connectivity, in case of link failure        |
| rapid VLAN spanning-tree   | Fast convergence, in case of link failure          |
| trunks  | vlan proliferation                     |
| portfast  | For LAN (PCs, Printers) fast convergence                     |
| bpduguard  | For LAN (PCs, Printers), prevents loops if switch plugged in, err-disabling port                     |

## 🌐 Topology:

<p float="center">
  <img src="images/Switching-1.png" width="950" /><br>
 
## Requirements:

1. DC-3 / DC-4
- show interfaces trunk
- show etherchannel summary
- show spanning-gree summary
- show spanning-tree interface E0/0 detail
- show spanning-tree interface E0/1 detail
- root guard on e0/0 & e0/1

2. DC-1 / DC-2
- show interfaces trunk
- show spanning-tree interface e0/0 
- show spanning-tree interface e0/1 
- show spanning-tree interface E0/0 detail
- show spanning-tree interface E0/0 detail

3. Ping
- LAN-1> ping 192.168.9.254
- LAN-2> ping 192.168.10.254
- LAN-3> ping 192.168.11.254
- LAN-4> ping 192.168.12.254

4. Failover Testing
- DC-1: interface e0/0 (shut)<br>
  LAN-2 > ping 192.168.9.254

- DC-1: interface e0/1 (shut)<br>
  LAN-1 > ping 192.168.10.254

- DC-2: interface e0/0 (shut)<br>
  LAN-4 > ping 192.168.11.254

- DC-2: interface e0/0 (shut)<br>
  LAN-3 > ping 192.168.12.254

## ✔️ Verification:

<p float="center">
  <img src="images/Switching-1a.png" width="950" /><br>

 Per topology, the correct ports are designated as ROOT, leading to perspective Root Bridges on DC-3 & DC-4 (Distribution Layer Switches)
 
  <img src="images/Switching-1b.png" width="950" /><br>

1) Confirms expected trunk creations, using set native vlan of (99) - industry practice to move off vlan 1
2) Redundant port channel (LACP shown)... even with required shutdowns on ports from requirments, this allows for proper pinging of servers through etherchannel
3) Verified Rapid Per VLAN spanning tree enabled<br>
4-6 Same verified as on DC-3 as DC-4
  
  <img src="images/Switching-1c.png" width="950" /><br>

With ports shutdown from requirement, LAN PCs are able to reach the .254 server addresses successfully.

<details>
 <summary><h3>Configurations </h3></summary>

 DC-1:
  ```
hostname DC-1

vtp mode transparent

spanning-tree mode rapid-pvst

vlan 9-10 

interface Ethernet0/0
 description link to DC-3 (DTP)
 switchport trunk allowed vlan 9,10
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 99
 media-type rj45
 negotiation auto

interface Ethernet0/1
 description link to DC-4 (DTP)
 switchport trunk allowed vlan 9,10
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 99
 shutdown
 media-type rj45
 negotiation auto
         
interface Ethernet0/2
 description hosts VLAN 9
 switchport access vlan 9
 switchport mode access
 media-type rj45
 negotiation auto
 spanning-tree portfast edge
 spanning-tree bpduguard enable

interface Ethernet0/3
 description hosts VLAN 10
 switchport access vlan 10
 switchport mode access
 media-type rj45
 negotiation auto
 spanning-tree portfast edge
 spanning-tree bpduguard enable
```
DC-2:
```
hostname DC-2

vtp mode transparent

spanning-tree mode rapid-pvst

vlan 11-12 

interface Ethernet0/0
 description link to DC-4 (Static Trunk)
 switchport trunk allowed vlan 11,12
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 99
 switchport mode trunk
 shutdown
 media-type rj45
 negotiation auto

interface Ethernet0/1
 description link to DC-3 (Static Trunk)
 switchport trunk allowed vlan 11,12
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 99
 switchport mode trunk
 media-type rj45
 negotiation auto

interface Ethernet0/2
 description hosts VLAN 11
 switchport access vlan 11
 switchport mode access
 media-type rj45
 negotiation auto
 spanning-tree portfast edge
 spanning-tree bpduguard enable

interface Ethernet0/3
 description hosts VLAN 12
 switchport access vlan 12
 switchport mode access
 media-type rj45
 negotiation auto
 spanning-tree portfast edge
 spanning-tree bpduguard enable
```
DC-3:
```
hostname DC-3

vtp mode transparent

spanning-tree mode rapid-pvst
spanning-tree extend system-id
spanning-tree vlan 1,10-11 priority 0
spanning-tree vlan 9,12 priority 4096

vlan 9-12 

interface Port-channel1
 switchport trunk allowed vlan 9-12
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 99
 switchport mode trunk
 switchport nonegotiate

interface Ethernet0/0
 description link to DC-1 (DTP)
 switchport trunk allowed vlan 9,10
 switchport trunk native vlan 99
 switchport mode dynamic desirable
 media-type rj45
 negotiation auto
 spanning-tree guard root

interface Ethernet0/1
 description link to DC-2 (Static Trunk)
 switchport trunk allowed vlan 11,12
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 99
 switchport mode trunk
 switchport nonegotiate
 media-type rj45
 negotiation auto
 spanning-tree guard root

interface Ethernet0/2
 description LACP EtherChannel
 switchport trunk allowed vlan 9-12
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 99
 switchport mode trunk
 switchport nonegotiate
 media-type rj45
 negotiation auto
 channel-group 1 mode active
         
interface Ethernet0/3
 description LACP EtherChannel
 switchport trunk allowed vlan 9-12
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 99
 switchport mode trunk
 switchport nonegotiate
 media-type rj45
 negotiation auto
 channel-group 1 mode active

interface Ethernet1/0
 description Server (VLAN 10)
 switchport access vlan 10
 switchport mode access
 switchport nonegotiate
 media-type rj45
 negotiation auto

interface Ethernet1/1
 description Server (VLAN 11)
 switchport access vlan 11
 switchport mode access
 switchport nonegotiate
 media-type rj45
 negotiation auto
```
DC-4:
```
hostname DC-4

vtp mode transparent

spanning-tree mode rapid-pvst
spanning-tree extend system-id
spanning-tree vlan 9,12 priority 0
spanning-tree vlan 10-11 priority 4096

vlan 9-12 

interface Port-channel1
 switchport trunk allowed vlan 9-12
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 99
 switchport mode trunk
 switchport nonegotiate

interface Ethernet0/0
 description link to DC-2 (Static Trunk)
 switchport trunk allowed vlan 11,12
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 99
 switchport mode trunk
 switchport nonegotiate
 media-type rj45
 negotiation auto
 spanning-tree guard root

interface Ethernet0/1
 description link to DC-1 (DTP)
 switchport trunk allowed vlan 9,10
 switchport trunk native vlan 99
 switchport mode dynamic desirable
 media-type rj45
 negotiation auto
 spanning-tree guard root

interface Ethernet0/2
 description LACP EtherChannel
 switchport trunk allowed vlan 9-12
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 99
 switchport mode trunk
 switchport nonegotiate
 media-type rj45
 negotiation auto
 channel-group 1 mode passive
         
interface Ethernet0/3
 description LACP EtherChannel
 switchport trunk allowed vlan 9-12
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 99
 switchport mode trunk
 switchport nonegotiate
 media-type rj45
 negotiation auto
 channel-group 1 mode passive

interface Ethernet1/0
 description Hosts (VLAN 9)
 switchport access vlan 9
 switchport mode access
 switchport nonegotiate
 media-type rj45
 negotiation auto

interface Ethernet1/1
 description Hosts (VLAN 12)
 switchport access vlan 12
 switchport mode access
 switchport nonegotiate
 media-type rj45
 negotiation auto
```

No Shuts on all interfaces:
```
interface Ethernet0/0
 no shut
!
interface Ethernet0/1
 no shut
!
interface Ethernet0/2
 no shut
!
interface Ethernet0/3
 no shut
!
```

 </details>




</details> 



<h2> 🤳 Connect with me:</h2>

[<img align="left" alt="JoshMadakor | YouTube" width="22px" src="https://cdn.jsdelivr.net/npm/simple-icons@v3/icons/youtube.svg" />][youtube]
[<img align="left" alt="JoshMadakor | Tik Tok" width="22px" src="https://cdn.jsdelivr.net/npm/simple-icons@v3/icons/tiktok.svg" />][tiktok]
[<img align="left" alt="JoshMadakor | LinkedIn" width="22px" src="https://cdn.jsdelivr.net/npm/simple-icons@v3/icons/linkedin.svg" />][linkedin]
[<img align="left" alt="JoshMadakor | Instagram" width="22px" src="https://cdn.jsdelivr.net/npm/simple-icons@v3/icons/instagram.svg" />][instagram]

[tiktok]: https://tiktok.com/upcoming...
[youtube]: https://www.youtube.com/@EvenSteveTech
[instagram]: https://www.instagram.com/upcoming...
[linkedin]: https://www.linkedin.com/in/steven-komono-71790197/
