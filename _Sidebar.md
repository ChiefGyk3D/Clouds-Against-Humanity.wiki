<!-- GENERATED from docs/wiki/_nav.yaml by scripts/gen_wiki_nav.py. Do not edit this
file by hand: add the page to the manifest and re-run the script. CI fails when this
file does not match the manifest. -->

**[Home](Home)** | **[Contents](Contents)** | **[Reading order](Reading-Order)** | **[Why this exists](Why-This-Exists)** | **[Give feedback](Give-Feedback-and-Open-an-Issue)**

<details open><summary><b>Core path: read in this order</b> (21)</summary>

1. [Start here if you are new](Start-Here-If-You-Are-New)
2. [What is the cloud](What-Is-the-Cloud)
3. [Networking basics](Networking-Basics-for-This-Project)
4. [Identity, secrets, zero trust](Identity-Secrets-and-Zero-Trust-Basics)
5. [Infrastructure as code](What-Is-Infrastructure-as-Code)
6. [Git and pull requests](Git-GitHub-and-Pull-Requests)
7. [Containers and Docker (optional)](Containers-and-Docker-Basics)
8. [How money works](How-Money-Works-in-the-Cloud)
9. [Enterprise habits](Enterprise-Engineering-Habits)
10. [Architecture overview](Architecture-Overview)
11. [Why ZTNA and not a VPN](Why-ZTNA-Not-a-VPN)
12. [Twingate](Twingate)
13. [DigitalOcean network and firewalls](DigitalOcean-Network-and-Firewalls)
14. [Droplet hardening](Droplet-Hardening)
15. [OpenTofu, stacks and modules](OpenTofu-Stacks-and-Modules)
16. [Spacelift](Spacelift)
17. [Doppler and secrets](Doppler-and-Secrets)
18. [CI, tests and the cost gate](CI-Tests-and-Cost-Gate)
19. [Threat model](Threat-Model)
20. [Lessons learned](Lessons-Learned)
21. [Roadmap](Roadmap)
- [Full list (21)](Contents#core-path-read-in-this-order)
</details>
<details><summary><b>Track 1: Foundations</b> (39)</summary>

<details><summary>OS and Linux, git and the terminal (14)</summary>

- [Git from zero](Git-From-Zero) · [The terminal and your first script](Terminal-and-Your-First-Script) · [Linux for enterprise beginners](Linux-for-Enterprise-Beginners) (est. steps) · [First hour on a new system](First-Hour-on-a-New-System-Updates-and-Baseline)
- [Patch management and automatic security updates](Patch-Management-and-Automatic-Security-Updates) · [Red and blue, and choosing your lab OS](Red-and-Blue-Yin-and-Yang-and-Your-Lab-OS) · [Virtual machines and hypervisors: desktop to datacenter](Virtual-Machines-Hypervisors-Desktop-and-Datacenter-Options) (draft)
- [Device firmware security: Intel ME, AMD PSP, MINIX and kernel design](Device-Firmware-Security-Intel-ME-AMD-PSP-MINIX-and-Kernel-Design) (draft) · [Virtual machines, containers and cloud service models](Virtual-Machines-Containers-and-Cloud-Service-Models) · [Kubernetes for beginners](Kubernetes-for-Beginners-What-It-Adds-Over-Docker-and-Compose) (draft)
- [Choosing a container engine: Docker, Podman, Kubernetes, Portainer and Cockpit](Choosing-a-Container-Engine-Docker-Podman-Kubernetes-Portainer-Cockpit) (draft) · [Self-hosting AI: Ollama, vLLM and the GPU stack](Self-Hosting-AI-Ollama-FrankenLLM-vLLM-and-the-GPU-Stack-PyTorch-CUDA-ROCm-and-Intel) (draft)
- [Windows, Active Directory and macOS](Windows-Active-Directory-and-macOS-in-the-Enterprise) · [Cron, systemd timers and init scripts versus systemd](Cron-Systemd-Timers-and-Init-Scripts-vs-Systemd) (draft)
</details>
<details><summary>Networking (5)</summary>

- [How a web request works](How-a-Web-Request-Works) · [DNS, Cloudflare and hosting your own website](DNS-Cloudflare-and-Hosting-Your-Own-Website) · [Subnets, NAT and firewalls by hand](Subnets-NAT-and-Firewalls-By-Hand) · [Behind a CDN: real client IPs and OSI basics](Behind-a-CDN-Real-Client-IPs-and-OSI-Basics)
- [IPv6 adoption and handling it safely](IPv6-Adoption-and-Handling-It-Safely)
</details>
<details><summary>Identity and secrets (7)</summary>

- [APIs and tokens from zero](APIs-and-Tokens-From-Zero) · [Hashing, encryption and keys](Hashing-Encryption-and-Keys) · [Secrets from day one](Secrets-From-Day-One) · [Password managers and passkeys](Password-Managers-and-Passkeys-What-Each-Protects-and-Where-They-Fail) (draft)
- [Disk and file encryption: VeraCrypt, TrueCrypt, BitLocker, FileVault, LUKS](Disk-and-File-Encryption-VeraCrypt-TrueCrypt-History-BitLocker-FileVault-and-LUKS) (draft) · [Enterprise identity: SSO, SAML and OIDC](Enterprise-Identity-SSO-SAML-OIDC)
- [Hardware security keys: YubiKey, Nitrokey, PIV](Hardware-Security-Keys-YubiKey-Nitrokey-Smart-Cards-and-PIV) (draft)
</details>
<details><summary>Infrastructure as code (8)</summary>

- [Data formats: JSON, YAML, HCL](Data-Formats-JSON-YAML-HCL) · [OpenTofu from zero](OpenTofu-From-Zero) · [OpenTofu plans, state, drift and recovery](Plans-State-Drift-and-Recovery) · [Ansible: configuration management versus provisioning](Ansible-Configuration-Management-Versus-Provisioning) (draft)
- [Native IaC versus open standards](Native-IaC-vs-Open-Standards-CloudFormation-ARM-Bicep-and-OpenTofu) (draft) · [Spacelift from zero](Spacelift-From-Zero) · [Build and destroy: one stack per service](Build-and-Destroy-Stack-Per-Service) · [Environments and promotion](Environments-and-Promotion-Dev-Staging-Production) (unbuilt)
</details>
<details><summary>Web hosting (5)</summary>

- [LAMP and LEMP from zero](LAMP-and-LEMP-From-Zero) · [WordPress and PHP security, WAFs and static sites](WordPress-and-PHP-Security-WAF-and-Static-Sites) · [Static against dynamic: Hugo, WordPress and recon](Static-vs-Dynamic-Sites-Hugo-and-WordPress-and-Recon) (draft)
- [WordPress at scale: CDN, WAF, caching and CI](WordPress-at-Scale-CDN-WAF-and-CI) · [Autoscaling and elasticity](Autoscaling-and-Elasticity-Scale-Out-Targets-Cooldowns-and-Cost-Caps) (draft)
</details>

- [Full list (39)](Contents#track-1-foundations)
</details>
<details><summary><b>Security tools and threat modeling</b> (8)</summary>

- [Threats in plain words](Threats-in-Plain-Words)
- [Security tools: Nmap, OpenVAS, Burp, Metasploit](Security-Tools-Basics-Nmap-OpenVAS-Burp-Metasploit)
- [Threat frameworks: STRIDE, ATT&CK, ATLAS](Threat-Frameworks-STRIDE-ATTACK-ATLAS)
- [Email security](Email-Security-DNS-Gateways-and-API-Driven-Protection)
- [Threat model exercise](Threat-Model-Exercise)
- [Threat Dragon exercise](Threat-Dragon-Exercise)
<details><summary>Digital forensics (2)</summary>

- [Memory forensics with Volatility 3](Memory-Forensics-Acquiring-RAM-and-Analyzing-It-with-Volatility-3) (draft) · [Disk forensics with Autopsy and The Sleuth Kit](Disk-Forensics-with-Autopsy-and-The-Sleuth-Kit) (draft)
</details>

- [Full list (8)](Contents#security-tools-and-threat-modeling)
</details>
<details><summary><b>Track 2: Defend and detect</b> (38)</summary>

<details><summary>Network and host defense (9)</summary>

- [Packet filters compared](Packet-Filters-Compared-iptables-nftables-ufw-pf) · [IDS and IPS: Snort and Suricata](IDS-and-IPS-Snort-and-Suricata) · [File integrity and alerting](File-Integrity-and-Alerting-Tripwire-AIDE-Wazuh) · [Rate limiting at every layer](Rate-Limiting-at-Every-Layer)
- [Plan for failure: blast radius and assuming breach](Plan-for-Failure-Blast-Radius-and-Assuming-Breach) · [Attack surface: list, shrink, measure](Attack-Surface-List-Shrink-Measure) (draft) · [Attack surface map: layer by layer](Attack-Surface-Map-Layer-by-Layer) (draft)
- [The DMZ and hardening an internet-facing host](The-DMZ-and-Hardening-a-Host-That-Faces-the-Internet) (draft) · [DMZ hardening checklist](DMZ-Hardening-Checklist) (draft)
</details>
<details><summary>Deception and honeypots (11)</summary>

- [Deception and honeypots: start here](Deception-and-Honeypots-Start-Here) · [What deception is](Deception-and-Honeypots-What-Deception-Is) (est. steps) · [Deception safety and law](Deception-and-Honeypots-Safety-and-Law) (est. steps) · [Plant a canary token](Deception-and-Honeypots-Plant-a-Canary) · [Honeyfiles on a host you own](Deception-and-Honeypots-Honeyfiles-on-Your-Host)
- [Deception alerts in the SIEM](Deception-and-Honeypots-Alerts-in-the-SIEM) · [Design a honeynet](Deception-and-Honeypots-Design-a-Honeynet) · [T-Pot at home](Deception-and-Honeypots-T-Pot-at-Home) (est. steps) · [Anatomy of a cloud honeypot](Deception-and-Honeypots-Cloud-Sensor-Anatomy) (est. steps) · [Cloud Cowrie for a weekend](Deception-and-Honeypots-Cloud-Cowrie-Weekend) (est. steps)
- [Read what arrived: Cowrie logs](Deception-and-Honeypots-Read-the-Sensor-Logs)
</details>
<details><summary>Detection and monitoring (14)</summary>

- [A small example: the enterprise landscape](Small-Example-Enterprise-Landscape) · [Logs, SIEM and detection basics](Logs-SIEM-and-Detection-Basics) · [Detection, Wazuh and the landscape](Detection-and-Monitoring-Wazuh-and-the-Landscape) (unbuilt) · [Wazuh SIEM and data pipelines](Wazuh-SIEM-and-Data-Pipelines) (est. steps)
- [Detecting Tor, I2P and VPN on a network](Detecting-and-Managing-Tor-I2P-and-VPN-on-a-Network-the-Defenders-View) (draft) · [Cloud telemetry: what and why](Cloud-Telemetry-What-and-Why) (draft) · [Multiple sites and identity](Multiple-Sites-and-Identity) (draft)
- [Telemetry crosses the trust boundary](Telemetry-Crosses-the-Trust-Boundary) (draft) · [Reading a dashboard as an operator](Reading-a-Dashboard-as-an-Operator) (draft) · [Grafana basics from a blank page](Grafana-Basics-From-a-Blank-Page) (est. steps) · [Grafana dashboards](Grafana-Dashboards)
- [Lab: synthetic multi-site monitoring stack](Lab-Demo-Monitoring-Stack) · [Build your own mini SOC](Build-Your-Own-Mini-SOC) (draft) · [Stage 2 home-side runbook](Stage-2-Home-Side-Runbook) (unbuilt)
</details>
<details><summary>Digital forensics (3)</summary>

- [DFIR toolkits and live triage](DFIR-Toolkits-and-Live-Triage-SIFT-Velociraptor-KAPE-and-the-Incident-Response-Workflow) (draft) · [Digital forensics foundations](Digital-Forensics-Foundations-Evidence-Handling-Chain-of-Custody-and-Order-of-Volatility) (draft) · [Network, log and timeline forensics](Network-Log-and-Timeline-Forensics-Packet-Captures-Logs-and-Plaso) (draft)
</details>
<details><summary>Device and credential security (1)</summary>

- [Open firmware and trustworthy hardware](Open-Firmware-and-Trustworthy-Hardware-coreboot-Heads-Nitrokey-and-Vendors-That-Ship-the-Intel-ME-Disabled) (draft)
</details>

- [Full list (38)](Contents#track-2-defend-and-detect)
</details>
<details><summary><b>Track 3: Privacy, anonymity and cryptocurrency</b> (20)</summary>

<details><summary>Cryptography and privacy (4)</summary>

- [Cryptography fundamentals](Cryptography-Fundamentals-Symmetric-Asymmetric-Hashing-Certificates-and-Keys) (draft) · [Privacy, security and anonymity](Privacy-Security-and-Anonymity-Three-Different-Things-and-Why-There-Is-No-Silver-Bullet) (draft) · [Privacy versus security](Privacy-vs-Security-Blinds-and-Locks-Physical-Security-and-Monero) (draft)
- [Hardware security modules and building your own with pico2hsm](Hardware-Security-Modules-What-They-Are-and-Building-Your-Own-with-pico2hsm) (draft)
</details>
<details><summary>Tor, I2P, VPN and browsing (9)</summary>

- [Tor, I2P and the darknet without the myths](Tor-I2P-and-the-Darknet-Without-the-Myths) (draft) · [How a VPN works](How-a-VPN-Works-Tunnels-What-It-Hides-What-It-Does-Not-and-What-an-Audit-Proves) (draft) · [How Tor works in depth](How-Tor-Works-in-Depth-Circuits-Relays-Directory-Authorities-and-Onion-Services) (draft) · [How I2P works](How-I2P-Works-Tunnels-Garlic-Routing-and-the-Network-Database) (draft)
- [The browsing setups compared](The-Browsing-Setups-Compared-Tor-Browser-Brave-Whonix-Tails-and-Qubes-with-Whonix) (draft) · [OPSEC for Tor and I2P](OPSEC-for-Tor-and-I2P-That-Holds-Up-Identities-Layers-Metadata-and-Habits) (draft) · [Hands-on Whonix and Qubes OS](Hands-On-Whonix-and-Qubes-OS-Gateway-Split-Compartments-Disposables-and-Policy-Prompts) (draft) · [The darknet landscape: markets, OPSEC and layering](The-Darknet-Landscape-Markets-OPSEC-Clearnet-and-Layering-Tor-I2P-and-VPN) (draft)
- [Lab: publish a web server as an onion service and an I2P site](Lab-Publish-a-Web-Server-as-a-Tor-Onion-Service-and-an-I2P-Site-Time-Boxed-and-Defensive) (draft)
</details>
<details><summary>Cryptocurrency (6)</summary>

- [Blockchain fundamentals](Blockchain-Fundamentals-Hashes-Blocks-Nodes-Consensus-and-Forks) (draft) · [How Bitcoin works](How-Bitcoin-Works-Keys-UTXOs-Mining-and-Why-It-Is-Pseudonymous-and-Traceable) (draft) · [How Monero works](How-Monero-Works-Compared-with-Bitcoin-and-Ethereum-DeFi-Mixers-Swaps-and-Ransomware) (draft) · [Wallets and key custody](Wallets-and-Key-Custody-Hot-and-Cold-Hardware-Wallets-Recovery-Shamir-and-Multisig) (draft)
- [Paper wallets and offline key generation](Paper-Wallets-Generators-and-Offline-Key-Generation-Tails-Electrum-and-Monero) (draft) · [Running Monero properly](Running-Monero-Properly-Hardware-Wallet-Qubes-and-Whonix-Offline-Wallet-and-PiNodeXMR) (draft)
</details>
<details><summary>Radio and off-grid (1)</summary>

- [Radio and off-grid communication](Radio-Off-Grid-Communication-LoRa-Meshtastic-Reticulum-Ham-and-SIGINT) (draft)
</details>

- [Full list (20)](Contents#track-3-privacy-anonymity-and-cryptocurrency)
</details>
<details><summary><b>Track 4: GRC and law</b> (9)</summary>

- [The CIA triad](The-CIA-Triad-Confidentiality-Integrity-Availability) (draft)
<details><summary>GRC, privacy law and data governance (4)</summary>

- [GRC in plain terms](GRC-Governance-Risk-and-Compliance-in-Plain-Terms-Laws-Frameworks-and-Attestations) (draft) · [US privacy law and the patchwork](US-Privacy-Law-No-General-Right-the-Patchwork-Data-Brokers-Social-Security-Numbers-and-License-Plate-Readers) (draft) · [Privacy law around the world](Privacy-Law-Around-the-World-GDPR-PIPEDA-POPIA-and-PIPL-Compared-With-the-United-States) (draft) · [Cross-tenant data flows, governance, retention and DLP](Cross-Tenant-Data-Governance-Retention-and-DLP)
</details>
<details><summary>Continuity, backups and recovery (4)</summary>

- [Business continuity and disaster recovery](Business-Continuity-and-Disaster-Recovery-BCP-and-DR) (draft) · [Backups, recovery and patching](Backups-Recovery-and-Patching) · [Backups deep dive](Backups-Deep-Dive-3-2-1-1-0-Immutability-and-Restore-Testing) (draft) · [RAID: continuity, not a backup](RAID-Levels-Parity-Rebuilds-and-Why-RAID-Is-Continuity-Not-a-Backup) (draft)
</details>

- [Full list (9)](Contents#track-4-grc-and-law)
</details>
<details><summary><b>Track 5: Build and operate</b> (32)</summary>

<details><summary>Stage guides and design (12)</summary>

- [Fork, private stacks, the pipeline](Fork-Private-Stacks-and-the-Pipeline) · [Labs: break it on purpose](Labs-Break-It-on-Purpose) · [Build it: zero accounts to stage 1](Build-It-From-Zero-Accounts-to-Stage-1) · [Variables, tfvars and secrets](Variables-Tfvars-and-Secrets) · [Teardown checklist](Teardown-Checklist)
- [Self-hosting: when and why, with SearXNG](Self-Hosting-When-and-Why-with-SearXNG-as-the-Worked-Example) (draft) · [Twingate service accounts in CAH](Twingate-Service-Accounts-in-CAH) · [Zero trust at home: two connectors and failover](Zero-Trust-at-Home-Two-Connectors-and-Failover)
- [Why not private droplets (yet)](Why-Not-Private-Droplets-Yet) (draft) · [Why I picked these tools](Why-I-Picked-These-Tools) · [From commit to pipeline](From-Commit-to-Pipeline) · [Trace one change end to end](Trace-One-Change-End-to-End)
</details>
<details><summary>Other clouds (10)</summary>

- [Why the clouds differ](Why-the-Clouds-Differ) (draft) · [AWS: account preparation](Provider-AWS-Account-Preparation) (draft) · [AWS: the same four pieces](Provider-AWS-The-Same-Four-Pieces) (draft) · [AWS: where the money goes](Provider-AWS-Cost-Lesson) (draft)
- [Azure: account preparation](Provider-Azure-Account-Preparation) (draft) · [Azure: the same four pieces](Provider-Azure-The-Same-Four-Pieces) (draft) · [Azure: where the money goes](Provider-Azure-Cost-Lesson) (draft) · [GCP: account preparation](Provider-GCP-Account-Preparation) (draft)
- [GCP: the same four pieces](Provider-GCP-The-Same-Four-Pieces) (draft) · [GCP: where the money goes](Provider-GCP-Cost-Lesson) (draft)
</details>
<details><summary>Enterprise practice (6)</summary>

- [Enterprise networks: campus, branch, data center, cloud](Enterprise-Networks-Campus-Branch-Datacenter-Cloud) · [Enterprise infrastructure differences](Enterprise-Infrastructure-Differences) · [Enterprise change management (not used here)](Enterprise-Change-Management-for-Beginners)
- [Enterprise identity and secrets at scale](Enterprise-Identity-and-Secrets-at-Scale) · [Working in a company: tickets, change, on-call, documentation](Working-in-a-Company-Tickets-Change-On-Call-and-Documentation) · [Careers, roles and what to learn next](Careers-Roles-and-What-to-Learn-Next)
</details>
<details><summary>Project process (4)</summary>

- [How this project is planned](How-This-Project-Is-Planned) · [Project status](Project-Status) · [Repository growth](Repository-Growth) · [Screenshots policy](Screenshots-Policy)
</details>

- [Full list (32)](Contents#track-5-build-and-operate)
</details>
<details><summary><b>Reference</b> (8)</summary>

- [Glossary](Glossary)
- [Settings reference](Settings-Reference)
- [Troubleshooting index](Troubleshooting-Index)
- [Terraform reference](Terraform-Reference)
- [Cost](https://github.com/ChiefGyk3D/Clouds-Against-Humanity/blob/main/docs/cost.md)
- [Secrets runbook](https://github.com/ChiefGyk3D/Clouds-Against-Humanity/blob/main/docs/spacelift-secrets.md)
- [Stage 0 guide](https://github.com/ChiefGyk3D/Clouds-Against-Humanity/blob/main/docs/stages/00-foundation.md)
- [Stage 1 guide](https://github.com/ChiefGyk3D/Clouds-Against-Humanity/blob/main/docs/stages/01-access.md)
- [Full list (8)](Contents#reference)
</details>
