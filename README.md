# Cybersecurity Home Lab

A multi-VM cybersecurity home lab built with Oracle VirtualBox, simulating a small enterprise network segment with an attacker machine, a server, and a monitored endpoint. This lab serves as the foundation for a companion project: [SIEM Threat Detection with Wazuh](#).

## Architecture

| Machine | Role | OS |
|---|---|---|
| Kali Linux | Attacker | Kali Linux |
| Ubuntu Server | SIEM Manager / Server | Ubuntu Server 26.04 LTS |
| Windows 11 | Monitored Endpoint | Windows 11 Home |

All three VMs use **Bridged network adapters**, so each receives its own IP directly from the home router — behaving as independent peers on the same LAN rather than hiding behind NAT.

## Setup Process

### 1. Hypervisor & OS Installation
Installed Oracle VirtualBox and created three VMs, each installed from its respective ISO (Kali Linux, Ubuntu Server, Windows 11).

### 2. Network Configuration & Troubleshooting

**Problem: Ubuntu Server interface stuck in NO-CARRIER**
The network interface never received an IP address.

![NO-CARRIER issue](screenshots/01-no-carrier-issue.png)

**Root cause: wrong adapter selected**
The Bridged Adapter's Name field was pointed at a virtual "Remote NDIS" adapter instead of the host's real Wi-Fi card.

![Wrong adapter selected](screenshots/02-wrong-adapter-selected.png)

Selecting the correct physical adapter from the dropdown resolved it:

![Adapter dropdown list](screenshots/03-adapter-dropdown-list.png)

**Resolution confirmed:**

![Network fixed with DHCP](screenshots/04-network-fixed-dhcp.png)

**Problem: IP addresses changed after switching home routers**
A router change mid-project caused a new DHCP subnet, changing every machine's IP.

![Ubuntu IP after network change](screenshots/05-ubuntu-ip-after-network-change.png)
![Windows ipconfig and ping success](screenshots/06-windows-ipconfig-ping-success.png)

**Problem: Kali's attack traffic showed the host laptop's IP, not Kali's own**
Kali was left in default NAT mode, masking its real address behind the host.

![Kali in NAT mode](screenshots/07-kali-nat-mode-ifconfig.png)

Switching Kali to Bridged mode gave it its own real LAN address:

![Kali bridged and reachable](screenshots/08-kali-bridged-ifconfig.png)

## Lessons Learned

- Bridged networking requires selecting the correct **physical** host adapter — a virtual/tethering adapter looks identical to a cabling fault but is a configuration issue.
- DHCP-based labs are convenient but fragile across network changes — every machine's IP (and any hard-coded references to it) must be re-verified after a router/network change.
- NAT-mode VMs mask their true identity on the network — any machine that needs individual attribution (e.g. an attacker box) must be Bridged.


## Author

**Thavindu Danuja**
BSc (Hons) Information Technology – Cyber Security Specialization, SLIIT
ISC² Certified in Cybersecurity (CC)
