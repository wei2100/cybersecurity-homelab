Tier 2 Architecture: Web Application Server (blue-web) Isolation & Deployment


1. Architectural Role & Network Segmentation

In the 3-tier enterprise attack-defense lab, blue-web acts as the isolated middle-tier application server. To enforce strict layer-by-layer lateral movement and prevent external attackers or the perimeter gateway from directly reaching the backend database tier, blue-web is provisioned with three segregated network interfaces:

Interface	VirtualBox Network Mode	Subnet / Static IP	Security & Routing Purpose
enp0s3
	NAT (Port Forward 2220 -> 22)	10.0.2.15/24 (DHCP)	Outbound internet access for package updates & isolated host-only SSH management.
enp0s8
	Internal Network (Corp-DB-Net)	10.20.20.20/24 (Static)	Backend DB Segment: Private L2 switch connecting exclusively to Blue-DB (10.20.20.30).
enp0s9
	Internal Network (Corp-Web-Net)	10.10.10.20/24 (Static)	Frontend DMZ Segment: Private L2 switch receiving proxied traffic from blue-gw (10.10.10.10).

• Hardware Footprint Optimization: Deployed on Ubuntu Minimal (Kernel 7.0.0-30-generic) with 1 vCPU / 2 GB RAM. By running a native Python Flask service under systemd instead of heavy container engines, total active RAM usage remains under 400 MB.

2. Troubleshooting Highlight: Resolving Ubuntu 26.04 (resolute) DEB822 Mirror 403 Forbidden

• Symptom: Running sudo apt update on a fresh Ubuntu Minimal installation failed with 403 Forbidden against regional mirror nodes.
• Root Cause: Modern Ubuntu releases (24.04 / 26.04) deprecate the legacy /etc/apt/sources.list in favor of the DEB822 format located at /etc/apt/sources.list.d/ubuntu.sources (requiring the plural key URIs:). Default regional mirror routing rejected specific client requests.
• Resolution: Reconfigured /etc/apt/sources.list.d/ubuntu.sources to point directly to the official upstream archive (resolute, resolute-updates, resolute-backports, and resolute-security) using clean DEB822 syntax, restoring full repository synchronization.

3. Application Stack, Security Baseline & Cross-Tier Verification

• Service & Principle of Least Privilege:
	• Installed lightweight native drivers (python3-flask, python3-pymysql, python3-redis, python3-pymongo) and deployed an internal HR/Ops portal under /opt/corp-portal.
	• Configured a dedicated systemd daemon (corp-portal.service) running strictly under a non-privileged service account (User=blue-web), intentionally embedding realistic development-stage vulnerabilities (hardcoded credentials, SQL Injection, and OS Command Injection) for upcoming red-team exercises.
• Host Firewall (ufw):
	• Enforced default deny (incoming) and allow (outgoing) policies, permitting inbound traffic exclusively on 22/tcp (SSH) and 5000/tcp (Flask Web). Outbound database queries (3306, 6379, 27017) rely on Linux stateful connection tracking (conntrack) without opening unnecessary ingress ports.
• End-to-End Integration Verification:
	• Verified L3 reachability to 10.20.20.30 (~0.32 ms latency) and confirmed live cross-tier database health (Redis:OK | MongoDB:OK) alongside authenticated MySQL corp_db queries.
