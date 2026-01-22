# Network Inspection & Service Discovery

## Objective

Demonstrate OS-level networking awareness by inspecting:

- Network interfaces and IP addressing
- Routing and default gateway configuration
- Listening TCP and UDP services

All observations are based on live system inspection using standard Linux networking tools.

---

## Environment

- OS: Linux
- User: `anurag`
- Tools used:
  - `ip` (iproute2)
  - `ss`
  - `systemd-resolved`
  - `sshd`

---

## Network Interfaces and Addressing

### Command

```bash
ip addr show
```

---

### Observed Interfaces

- Loopback Interface (lo)
  - Status: UP
  - Purpose: Internal host communication
- Addresses:
  - IPv4: 127.0.0.1/8
  - IPv6: ::1/128
- Scope:
  - Host-only (traffic never leaves the system)

This interface is used for local inter-process communication and is present on all Linux systems.

---

- Primary Network Interface (ens18)
  - Status: UP
  - Type: Ethernet
  - MTU: 1500
  - MAC Address: bc:24:11:af:18:40
  - Alternative name: enp0s18

- IPv4 Configuration
  - Address: 192.168.0.102/24
  - Broadcast: 192.168.0.255
  - Scope: Global (reachable within the local network)

- IPv6 Configuration
  - Address: fe80::be24:11ff:feaf:1840/64
  - Scope: Link-local

This interface provides connectivity to the local network and serves as the primary ingress and egress point for the host.

---

## Routing Configuration

### Command

```bash
ip route show
```

---

### Routing Table

```nginx
default via 192.168.0.1 dev ens18 proto static
192.168.0.0/24 dev ens18 proto kernel scope link src 192.168.0.102
```

---

Interpretation

Default Route

Gateway: 192.168.0.1

Interface: ens18

Used for all traffic destined outside the local subnet

Local Subnet Route

Network: 192.168.0.0/24

Interface: ens18

Kernel-managed route for direct LAN communication

This routing setup allows direct communication with hosts on the local network and forwards all other traffic to the configured gateway.

Listening Services and Open Ports
Commands
ss -tuln
sudo ss -tunlp

Listening Sockets (Summary)
Protocol	Port	Address	Process	Scope
TCP	22	0.0.0.0	sshd	Network-facing
TCP	22	[::]	sshd	Network-facing
TCP	53	127.0.0.53	systemd-resolved	Local only
TCP	53	127.0.0.54	systemd-resolved	Local only
UDP	53	127.0.0.53	systemd-resolved	Local only
UDP	53	127.0.0.54	systemd-resolved	Local only
Service Details
SSH (Secure Shell)

Port: 22

Protocol: TCP

Process: sshd

Listening on:

All IPv4 interfaces (0.0.0.0)

All IPv6 interfaces ([::])

SSH provides remote administrative access to the system and is the only service exposed beyond the loopback interface.

DNS Stub Resolver

Port: 53

Protocols: TCP and UDP

Process: systemd-resolved

Listening addresses:

127.0.0.53

127.0.0.54

The DNS resolver is bound exclusively to loopback addresses and is used by local processes for name resolution. It is not accessible from the network.

Security Observations

Only one externally reachable service (SSH) is present.

All DNS functionality is restricted to localhost.

No unnecessary services are listening on public interfaces.

The system follows a minimal exposure model by default.

Evidence Files

The following files are included in this repository as evidence:

ip_addr.txt — interface and address configuration

ip_route.txt — routing table

ss_tuln.txt — listening sockets (numeric)

ss_tunlp.txt — listening sockets with process ownership

Conclusion

This inspection confirms that the system has:

A single active network interface with IPv4 and IPv6 support

A simple and predictable routing configuration

A minimal set of listening services with clear separation between local-only and network-facing processes


