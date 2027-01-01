# DHCP Bindings

Fixed addresses set on the ISP router (ZTE F8648P), under LAN > IPv4 > DHCP Binding.

| Device | IP | Why it must not move |
|--------|----|----------------------|
| Desktop PC | `192.168.100.132` | NFS server for the second backup copy |
| Beelink (`nic0`) | `192.168.100.10` | Proxmox host. Also set as static on the host itself |
| HP printer | `192.168.100.69` | Fixed address for printing and the Homarr tile |

MAC addresses are left out because this repo is public.
