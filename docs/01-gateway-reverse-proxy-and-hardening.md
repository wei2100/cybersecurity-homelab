# Tier 1: DMZ Perimeter Gateway & Reverse Proxy Hardening (`blue-gw`)

## 1. Architectural Role & Security Design
`blue-gw` serves as the sole external entry point (DMZ) for the 3-tier segmented enterprise lab, decoupling external traffic from internal application and database tiers.

* **Traffic Termination & Obfuscation:** Terminates external HTTP (`80/tcp`) requests via Nginx and proxies traffic to the internal Web tier (`10.10.10.20:5000`), concealing internal topology and application stack fingerprints.
* **Strict Layer-2/Layer-3 Isolation:** Bridged only to the simulated public network (`Host-Only #2`) and frontend internal network (`Corp-Web-Net`). Physically disconnected from the backend database network (`Corp-DB-Net`) to prevent direct lateral movement from the perimeter.
* **Resource Footprint:** Deployed on **Ubuntu 26.04.1 LTS (Minimized)** with **1 vCPU / 1024 MB RAM**, running native systemd services without Docker to eliminate double-NAT overhead and conserve host memory.

---

## 2. Network Segmentation Blueprint

| Interface | VirtualBox Network | IPv4 Assignment | Security & Routing Role |
| :--- | :--- | :--- | :--- |
| **`enp0s3`** | `NAT` (`127.0.0.1:2210 -> 22`) | DHCP (`10.0.2.15/24`) | Out-of-band SSH management & package updates (`route-metric: 100`) |
| **`enp0s8`** | `Host-Only Adapter #2` | Static `192.168.68.10/24` | Simulated public-facing interface (Red Team Kali entry point; no default gateway) |
| **`enp0s9`** | `Internal: Corp-Web-Net` | Static `10.10.10.10/24` | Isolated frontend transit link to `blue-web` (`10.10.10.20`; no default gateway) |
| **NIC 4** | *Disabled* | N/A | Enforces physical air-gap from `Corp-DB-Net` (`10.20.20.0/24`) |

---

## 3. Hardening Implementation Highlights

### 3.1 Nginx Reverse Proxy & Header Security (`/etc/nginx/sites-available/corp-proxy.conf`)
* **Version Fingerprint Suppression:** Disabled `server_tokens` to prevent banner grabbing of specific Nginx versions during reconnaissance.
* **Client IP Forwarding:** Configured `X-Real-IP` and `X-Forwarded-For` headers so backend Blue Team logs retain the true external attacker IP rather than the gateway's internal NAT address.
* **Defense-in-Depth Headers & DoS Mitigation:** Enforced `X-Frame-Options`, `X-Content-Type-Options`, and `X-XSS-Protection`, alongside strict proxy timeouts (`10s` connect / `30s` read) to mitigate slow-connection resource exhaustion.

### 3.2 Perimeter Firewall (`UFW`)
Enforced a default-deny ingress policy, exposing only administrative SSH and public HTTP:
```bash
ufw default deny incoming && ufw default allow outgoing
ufw allow 22/tcp && ufw allow 80/tcp && ufw --force enable
```

---

## 4. Engineering Troubleshooting & Root-Cause Analysis

1. **Hot-Enabled VirtualBox DHCP Lease Failure on `enp0s8`**
   * *Issue:* Enabling the VirtualBox DHCP server on `Host-Only Adapter #2` while the VM was active did not assign an IPv4 lease to `enp0s8` after `netplan apply`.
   * *Resolution:* Re-architected `enp0s8` to a static IP (`192.168.68.10/24` without a default gateway). This mirrors production DMZ standards where public-facing gateways require deterministic static IPs and avoids default-route hijacking against `enp0s3`.
2. **Kernel-Level Routing Isolation Verification on Minimized OS**
   * *Issue:* `iputils-ping` is stripped from Ubuntu Minimal images, preventing standard ICMP reachability tests.
   * *Resolution:* Verified isolation directly against the Linux kernel routing table using `ip route get 10.20.20.30`. Output confirmed no internal route exists for the DB subnet (`via 10.0.2.2 dev enp0s3`), proving packets destined for Tier 3 are dropped at the perimeter.

---

## 5. End-to-End & Red Team Validation

* **Full-Chain Application Flow:** External requests to `http://192.168.68.10` successfully traversed `blue-gw:80` $\rightarrow$ `blue-web:5000` $\rightarrow$ `Blue-DB:3306`, rendering the internal HR portal and querying MySQL records seamlessly.
* **Adversarial Reconnaissance (`Kali Linux @ 192.168.68.3`):** Executed `nmap -sV -p 22,80 192.168.68.10`. Confirmed only ports `22` and `80` are exposed, and `80/tcp` reports `http nginx` with version metadata stripped.
* **Snapshot Baseline:** Captured clean power-off state as `01-clean-baseline` across all tiers for repeatable attack/defense exercises.
