# 🚀 Home Lab & Network Infrastructure

Documentation, architecture blueprints and service configuration for my homelab environment.

--- 
## 🔧 Hardware & Software
* **Compute:** Dedicated node running **Proxmox VE**.
*  **Storage:** Independent **TrueNAS** server for storage.
*  **Routing:** Router Huawei DN8245X6-10 from ISP. Planned migration to **Cudy WR2100 (flashed with OpenWRT)**.
*  **Access Layer:** 8-port Unmanaged Gigabit Switch.
*  **Services:** Docker Compose Stacks, Nginx Proxy Manager, Pi-hole (for Local DNS/AdBlock), Vaultwarden, Portainer, WireGuard and Jellyfin.

---

## 🗺️ Current Architecture & Future Roadmap

### Current Setup (Phase 1):
* **Network Topology:** Single Flat Subnet managed by ISP Router.
* **Service Deployment:** Containerized applications running via Docker Compose stacks.
* **Storage Access:** Network-Attached Storage provided by TrueNAS node.

### Planned Architecture (Phase 2):
* **Hardware Upgrade:** Deployment of **Cudy WR2100** running **OpenWrt**.
* **Network Segmentation (802.1Q VLANs):**
  * **VLAN 10 (LAB / MGMT):** Dedicated zone for Proxmox, TrueNAS, and admin tools.
  * **VLAN 20 (Home LAN):** General household devices (no access to management interfaces).
  * **VLAN 30 (IoT Isolation):** Smart home gear isolated from internal subnets.
  * **VLAN 40 (Guest Network):** Guest traffic routed straight to WAN.
