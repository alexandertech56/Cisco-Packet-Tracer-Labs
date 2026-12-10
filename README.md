# Cisco Packet Tracer Labs
 
Beginner-friendly Cisco Packet Tracer labs for our cybersecurity and networking club.
 
---
 
## Lab 1: Build Your First Network
 
**Level:** Beginner
**Goal:** Build a small network from scratch — connect two LANs with a router, add a web server, and prove it all works. Along the way: cabling, IP addressing, router/switch configuration, watching packets travel, and basic security.
 
### Key Terms
 
| Term | What it means |
|---|---|
| LAN | Local Area Network: devices in one small area (a room, a school lab, a home) |
| IP address | A logical address that identifies a device on a network (e.g. `192.168.10.10`) |
| Subnet mask | Tells a device which part of an IP address is the network and which part is the host |
| Default gateway | The router address a device uses to reach other networks |
| MAC address | A hardware address burned into a network card — switches use these |
| Switch | Connects devices inside a LAN, forwards frames using MAC addresses |
| Router | Connects different networks, forwards packets using IP addresses |
| Server | A computer that provides a service (like web pages) to clients |
| Ping | A test that sends a small message to see if another device replies |
| ARP | Finds the MAC address that goes with an IP address |
 
### Cable Reference
 
| Cable | Used for | Notes |
|---|---|---|
| Straight-through | Connecting different device types (PC to switch, switch to router) | Copper, up to ~100 m |
| Crossover | Connecting like devices (switch to switch, PC to PC) | Copper, up to ~100 m |
| Console (rollover) | Managing a switch or router from a PC's console port | Used for first setup |
| Fiber optic | Long distances and high speeds | Light instead of electricity, bigger capacity |
 
### Topology
 
```
PC1 ---+          +--- PC3
       +--- S1 --- R1 (2 ports) --- S2 ---+
PC2 ---+          +--- Server
 
   LAN A: 192.168.10.0/24   LAN B: 192.168.20.0/24
```
 
**Devices:** 1 router (2911), 2 switches (2960), 3 PCs, 1 server. All links use Copper Straight-Through cable.
 
### Addressing Table
 
| Device | Interface | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| R1 | G0/0 | 192.168.10.1 | 255.255.255.0 | n/a |
| R1 | G0/1 | 192.168.20.1 | 255.255.255.0 | n/a |
| PC1 | NIC | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC2 | NIC | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 |
| PC3 | NIC | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |
| Server | NIC | 192.168.20.100 | 255.255.255.0 | 192.168.20.1 |
 
> Tip: save your `.pkt` file after each part (File > Save).
 
---
 
### Part 0: Place Devices (5 min)
 
1. Open Packet Tracer and start a new file.
2. Drag out 1 router (2911), 2 switches (2960), 3 PCs, and 1 server.
3. Arrange them like the topology diagram.
4. Rename each device: R1, S1, S2, PC1, PC2, PC3, Server.
 
### Part 1: Cabling (8 min)
 
Use **Copper Straight-Through** cable (solid black line) for all of these:
 
| From | To | Ports |
|---|---|---|
| PC1 | S1 | FastEthernet0 to Fa0/1 |
| PC2 | S1 | FastEthernet0 to Fa0/2 |
| S1 | R1 | Fa0/24 to G0/0 |
| PC3 | S2 | FastEthernet0 to Fa0/1 |
| Server | S2 | FastEthernet0 to Fa0/2 |
| S2 | R1 | Fa0/24 to G0/1 |
 
> Note: link lights start red/amber and turn green after ~30 seconds. Router links stay red until Part 3.
 
**Questions:** Why straight-through instead of crossover here? Which device connects devices within a LAN? Which connects different networks? What does a red/amber link light tell you vs. green?
 
### Part 2: Configure PCs and Server (8 min)
 
1. Click a PC → **Desktop → IP Configuration**.
2. Select **Static**, enter the IP, subnet mask, and gateway from the table above.
3. Repeat for PC2, PC3, and the Server.
 
**Questions:** What does the default gateway do? Why are PC1 and PC3 on different networks? With mask `255.255.255.0`, which part of `192.168.10.10` is network vs. host?
 
### Part 3: Configure the Router (12 min)
 
Click R1 → **CLI** tab. If prompted with the initial configuration dialog, type `no`. Then:
 
```
enable
configure terminal
hostname R1
interface g0/0
ip address 192.168.10.1 255.255.255.0
no shutdown
exit
interface g0/1
ip address 192.168.20.1 255.255.255.0
no shutdown
exit
end
copy running-config startup-config
```
 
Verify with `show ip interface brief` (both interfaces should say **up/up**), then `show ip route`.
 
**Questions:** What does `no shutdown` do? Why might off-by-default interfaces be a good security default? What does the `C` at the start of a `show ip route` line mean? Why run `copy running-config startup-config`?
 
### Part 4: Test and Troubleshoot (8 min)
 
On PC1 → **Desktop → Command Prompt**:
 
```
ping 192.168.10.11   (PC2, same LAN)
ping 192.168.20.10   (PC3, other LAN)
ping 192.168.20.100  (Server)
```
 
> Note: the first ping in a series often times out — normal, the network is still learning addresses (ARP).
 
**Challenge:** clear PC1's default gateway and ping PC3 again, then restore it.
 
**Questions:** With no gateway, did pinging PC2 still work? PC3? Why the difference? Compare TTL between a reply from PC2 and PC3 — what's different and why?
 
### Part 5: Web Server (7 min)
 
1. Click the Server → **Services → HTTP** → make sure it's **On**.
2. Click **Edit** next to `index.html`, add your name, save.
3. On PC1 → **Desktop → Web Browser** → go to `http://192.168.20.100`.
 
**Questions:** Which device serves the page vs. requests it? Did the traffic cross the router — how do you know?
 
### Part 6: Simulation Mode (8 min)
 
1. Click **Simulation** tab → **Edit Filters** → show only **ICMP** and **ARP**.
2. Ping the server from PC1. Click **Capture/Forward** one step at a time.
3. Inspect the packet envelopes at each device.
 
**Questions:** First packet type sent — ARP or ICMP? Which devices did the packet pass through between PC1 and the Server? Which OSI layer does the switch work at — the router?
 
### Part 7: Basic Security (5 min)
 
On R1's CLI:
 
```
enable
configure terminal
enable password cisco123
end
show running-config
```
 
**Question:** can you read the password in the config?
 
Then:
 
```
configure terminal
enable secret cisco456
no enable password
end
show running-config
```
 
**Question:** what changed?
 
### Part 8: Wrap-Up (5 min)
 
- What's the difference between a switch, a router, and a server?
- What went wrong or confused you, and how did you fix it?
- Name one real place you'd find a network like this.
 
---
 
### Facilitator Notes
 
- Part 3 (CLI) is where beginners get stuck — project the commands and go slowly.
- If a ping fails, check in order: link lights, IP/mask/gateway typos, both router interfaces up/up.
- Common mistakes: forgetting `no shutdown`, wiring a switch to the wrong router port.
- Short on time? Skip Part 7 (security) — it stands alone.
- Have everyone save the `.pkt` file after each part.
- An instructor answer key for this lab is kept separately and isn't published in this public repo.
 
---
 
*Part of my [cybersecurity club lab series](https://github.com/alexandertech56) — see also: [Wireshark-labs](https://github.com/alexandertech56/Wireshark-labs), [TryHackMe-Writeups](https://github.com/alexandertech56/TryHackMe-Writeups)*
 
