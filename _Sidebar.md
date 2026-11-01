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
<details><summary><b>Foundations: OS and Linux</b> (13)</summary>

- [Linux for enterprise beginners](Linux-for-Enterprise-Beginners) (est. steps)
- [The terminal and your first script](Terminal-and-Your-First-Script)
- [Virtual machines and hypervisors: desktop to datacenter](Virtual-Machines-Hypervisors-Desktop-and-Datacenter-Options) (draft)
<details><summary>Recovery, patching, virtual machines and Windows (10)</summary>

- [Backups deep dive](Backups-Deep-Dive-3-2-1-1-0-Immutability-and-Restore-Testing) (draft) · [Backups, recovery and patching](Backups-Recovery-and-Patching) · [Business continuity and disaster recovery](Business-Continuity-and-Disaster-Recovery-BCP-and-DR) (draft) · [First hour on a new system](First-Hour-on-a-New-System-Updates-and-Baseline)
- [Patch management and automatic security updates](Patch-Management-and-Automatic-Security-Updates) · [Radio and off-grid communication](Radio-Off-Grid-Communication-LoRa-Meshtastic-Reticulum-Ham-and-SIGINT) (draft) · [RAID: continuity, not a backup](RAID-Levels-Parity-Rebuilds-and-Why-RAID-Is-Continuity-Not-a-Backup) (draft)
- [Red and blue, and choosing your lab OS](Red-and-Blue-Yin-and-Yang-and-Your-Lab-OS) · [Virtual machines, containers and cloud service models](Virtual-Machines-Containers-and-Cloud-Service-Models) · [Windows, Active Directory and macOS](Windows-Active-Directory-and-macOS-in-the-Enterprise)
</details>

- [Full list (13)](Contents#foundations-os-and-linux)
</details>
<details><summary><b>Foundations: networking</b> (5)</summary>

- [How a web request works](How-a-Web-Request-Works)
- [Subnets, NAT and firewalls by hand](Subnets-NAT-and-Firewalls-By-Hand)
- [IPv6 adoption and handling it safely](IPv6-Adoption-and-Handling-It-Safely)
- [DNS, Cloudflare and hosting your own website](DNS-Cloudflare-and-Hosting-Your-Own-Website)
- [Behind a CDN: real client IPs and OSI basics](Behind-a-CDN-Real-Client-IPs-and-OSI-Basics)
- [Full list (5)](Contents#foundations-networking)
</details>
<details><summary><b>Foundations: identity and secrets</b> (10)</summary>

- [APIs and tokens from zero](APIs-and-Tokens-From-Zero)
- [Hashing, encryption and keys](Hashing-Encryption-and-Keys)
- [Secrets from day one](Secrets-From-Day-One)
<details><summary>Identity, risk and privacy (7)</summary>

- [Cryptography fundamentals](Cryptography-Fundamentals-Symmetric-Asymmetric-Hashing-Certificates-and-Keys) (draft) · [Enterprise identity: SSO, SAML and OIDC](Enterprise-Identity-SSO-SAML-OIDC) · [Plan for failure: blast radius and assuming breach](Plan-for-Failure-Blast-Radius-and-Assuming-Breach) · [Privacy law around the world](Privacy-Law-Around-the-World-GDPR-PIPEDA-POPIA-and-PIPL-Compared-With-the-United-States) (draft)
- [Privacy versus security](Privacy-vs-Security-Blinds-and-Locks-Physical-Security-and-Monero) (draft) · [The CIA triad](The-CIA-Triad-Confidentiality-Integrity-Availability) (draft) · [US privacy law and the patchwork](US-Privacy-Law-No-General-Right-the-Patchwork-Data-Brokers-Social-Security-Numbers-and-License-Plate-Readers) (draft)
</details>

- [Full list (10)](Contents#foundations-identity-and-secrets)
</details>
<details><summary><b>Foundations: infrastructure as code</b> (7)</summary>

- [Git from zero](Git-From-Zero)
- [OpenTofu from zero](OpenTofu-From-Zero)
- [Environments and promotion](Environments-and-Promotion-Dev-Staging-Production) (unbuilt)
- [Data formats: JSON, YAML, HCL](Data-Formats-JSON-YAML-HCL)
- [OpenTofu plans, state, drift and recovery](Plans-State-Drift-and-Recovery)
- [Build and destroy: one stack per service](Build-and-Destroy-Stack-Per-Service)
- [Spacelift from zero](Spacelift-From-Zero)
- [Full list (7)](Contents#foundations-infrastructure-as-code)
</details>
<details><summary><b>Foundations: web hosting</b> (4)</summary>

- [LAMP and LEMP from zero](LAMP-and-LEMP-From-Zero)
- [WordPress and PHP security, WAFs and static sites](WordPress-and-PHP-Security-WAF-and-Static-Sites)
- [Static against dynamic: Hugo, WordPress and recon](Static-vs-Dynamic-Sites-Hugo-and-WordPress-and-Recon) (draft)
- [WordPress at scale: CDN, WAF, caching and CI](WordPress-at-Scale-CDN-WAF-and-CI)
- [Full list (4)](Contents#foundations-web-hosting)
</details>
<details><summary><b>Foundations: security tools and threat modeling</b> (18)</summary>

<details><summary>Threats, privacy networks and cryptocurrency (18)</summary>

- [Threats in plain words](Threats-in-Plain-Words) · [Security tools: Nmap, OpenVAS, Burp, Metasploit](Security-Tools-Basics-Nmap-OpenVAS-Burp-Metasploit) · [Threat frameworks: STRIDE, ATT&CK, ATLAS](Threat-Frameworks-STRIDE-ATTACK-ATLAS) · [Email security](Email-Security-DNS-Gateways-and-API-Driven-Protection) · [Threat model exercise](Threat-Model-Exercise)
- [Threat Dragon exercise](Threat-Dragon-Exercise) · [Tor, I2P and the darknet without the myths](Tor-I2P-and-the-Darknet-Without-the-Myths) (draft) · [How a VPN works](How-a-VPN-Works-Tunnels-What-It-Hides-What-It-Does-Not-and-What-an-Audit-Proves) (draft) · [How Tor works in depth](How-Tor-Works-in-Depth-Circuits-Relays-Directory-Authorities-and-Onion-Services) (draft) · [How I2P works](How-I2P-Works-Tunnels-Garlic-Routing-and-the-Network-Database) (draft)
- [Privacy, security and anonymity](Privacy-Security-and-Anonymity-Three-Different-Things-and-Why-There-Is-No-Silver-Bullet) (draft) · [The browsing setups compared](The-Browsing-Setups-Compared-Tor-Browser-Brave-Whonix-Tails-and-Qubes-with-Whonix) (draft) · [Blockchain fundamentals](Blockchain-Fundamentals-Hashes-Blocks-Nodes-Consensus-and-Forks) (draft)
- [The darknet landscape: markets, OPSEC and layering](The-Darknet-Landscape-Markets-OPSEC-Clearnet-and-Layering-Tor-I2P-and-VPN) (draft) · [How Bitcoin works](How-Bitcoin-Works-Keys-UTXOs-Mining-and-Why-It-Is-Pseudonymous-and-Traceable) (draft) · [How Monero works](How-Monero-Works-Compared-with-Bitcoin-and-Ethereum-DeFi-Mixers-Swaps-and-Ransomware) (draft) · [Wallets and key custody](Wallets-and-Key-Custody-Hot-and-Cold-Hardware-Wallets-Recovery-Shamir-and-Multisig) (draft)
- [Running Monero properly](Running-Monero-Properly-Hardware-Wallet-Qubes-and-Whonix-Offline-Wallet-and-PiNodeXMR) (draft)
</details>

- [Full list (18)](Contents#foundations-security-tools-and-threat-modeling)
</details>
<details><summary><b>Foundations: network and host defense</b> (8)</summary>

- [Packet filters compared](Packet-Filters-Compared-iptables-nftables-ufw-pf)
- [IDS and IPS: Snort and Suricata](IDS-and-IPS-Snort-and-Suricata)
- [The DMZ and hardening an internet-facing host](The-DMZ-and-Hardening-a-Host-That-Faces-the-Internet) (draft)
<details><summary>More defense lessons and checklists (5)</summary>

- [File integrity and alerting](File-Integrity-and-Alerting-Tripwire-AIDE-Wazuh) · [Rate limiting at every layer](Rate-Limiting-at-Every-Layer) · [Attack surface: list, shrink, measure](Attack-Surface-List-Shrink-Measure) (draft) · [Attack surface map: layer by layer](Attack-Surface-Map-Layer-by-Layer) (draft)
- [DMZ hardening checklist](DMZ-Hardening-Checklist) (draft)
</details>

- [Full list (8)](Contents#foundations-network-and-host-defense)
</details>
<details><summary><b>Foundations: deception and honeypots</b> (11)</summary>

- [Deception and honeypots: start here](Deception-and-Honeypots-Start-Here)
- [What deception is](Deception-and-Honeypots-What-Deception-Is) (est. steps)
- [Plant a canary token](Deception-and-Honeypots-Plant-a-Canary)
<details><summary>Safety, hands-on and cloud honeypot lessons (8)</summary>

- [Deception safety and law](Deception-and-Honeypots-Safety-and-Law) (est. steps) · [Honeyfiles on a host you own](Deception-and-Honeypots-Honeyfiles-on-Your-Host) · [Deception alerts in the SIEM](Deception-and-Honeypots-Alerts-in-the-SIEM) · [Design a honeynet](Deception-and-Honeypots-Design-a-Honeynet) · [T-Pot at home](Deception-and-Honeypots-T-Pot-at-Home) (est. steps)
- [Anatomy of a cloud honeypot](Deception-and-Honeypots-Cloud-Sensor-Anatomy) (est. steps) · [Cloud Cowrie for a weekend](Deception-and-Honeypots-Cloud-Cowrie-Weekend) (est. steps) · [Read what arrived: Cowrie logs](Deception-and-Honeypots-Read-the-Sensor-Logs)
</details>

- [Full list (11)](Contents#foundations-deception-and-honeypots)
</details>
<details><summary><b>Detection and monitoring</b> (13)</summary>

- [Logs, SIEM and detection basics](Logs-SIEM-and-Detection-Basics)
- [Build your own mini SOC](Build-Your-Own-Mini-SOC) (draft)
- [Grafana basics from a blank page](Grafana-Basics-From-a-Blank-Page) (est. steps)
- [A small example: the enterprise landscape](Small-Example-Enterprise-Landscape)
- [Detection, Wazuh and the landscape](Detection-and-Monitoring-Wazuh-and-the-Landscape) (unbuilt)
- [Wazuh SIEM and data pipelines](Wazuh-SIEM-and-Data-Pipelines) (est. steps)
<details><summary>Telemetry, sites and dashboards (7)</summary>

- [Cloud telemetry: what and why](Cloud-Telemetry-What-and-Why) (draft) · [Multiple sites and identity](Multiple-Sites-and-Identity) (draft) · [Telemetry crosses the trust boundary](Telemetry-Crosses-the-Trust-Boundary) (draft) · [Reading a dashboard as an operator](Reading-a-Dashboard-as-an-Operator) (draft)
- [Stage 2 home-side runbook](Stage-2-Home-Side-Runbook) (unbuilt) · [Grafana dashboards](Grafana-Dashboards) · [Lab: synthetic multi-site monitoring stack](Lab-Demo-Monitoring-Stack)
</details>

- [Full list (13)](Contents#detection-and-monitoring)
</details>
<details><summary><b>Foundations: enterprise practice</b> (7)</summary>

- [Enterprise networks: campus, branch, data center, cloud](Enterprise-Networks-Campus-Branch-Datacenter-Cloud)
- [Enterprise infrastructure differences](Enterprise-Infrastructure-Differences)
- [Working in a company: tickets, change, on-call, documentation](Working-in-a-Company-Tickets-Change-On-Call-and-Documentation)
- [Enterprise change management (not used here)](Enterprise-Change-Management-for-Beginners)
- [Enterprise identity and secrets at scale](Enterprise-Identity-and-Secrets-at-Scale)
- [GRC in plain terms](GRC-Governance-Risk-and-Compliance-in-Plain-Terms-Laws-Frameworks-and-Attestations) (draft)
- [Careers, roles and what to learn next](Careers-Roles-and-What-to-Learn-Next)
- [Full list (7)](Contents#foundations-enterprise-practice)
</details>
<details><summary><b>Foundations: data governance</b> (1)</summary>

- [Cross-tenant data flows, governance, retention and DLP](Cross-Tenant-Data-Governance-Retention-and-DLP)
- [Full list (1)](Contents#foundations-data-governance)
</details>
<details><summary><b>Stage guides and design</b> (11)</summary>

- [Fork, private stacks, the pipeline](Fork-Private-Stacks-and-the-Pipeline)
- [Labs: break it on purpose](Labs-Break-It-on-Purpose)
- [Build it: zero accounts to stage 1](Build-It-From-Zero-Accounts-to-Stage-1)
<details><summary>Build notes, design choices and the pipeline (8)</summary>

- [Variables, tfvars and secrets](Variables-Tfvars-and-Secrets) · [Teardown checklist](Teardown-Checklist) · [Twingate service accounts in CAH](Twingate-Service-Accounts-in-CAH) · [Zero trust at home: two connectors and failover](Zero-Trust-at-Home-Two-Connectors-and-Failover)
- [Why not private droplets (yet)](Why-Not-Private-Droplets-Yet) (draft) · [Why I picked these tools](Why-I-Picked-These-Tools) · [From commit to pipeline](From-Commit-to-Pipeline) · [Trace one change end to end](Trace-One-Change-End-to-End)
</details>

- [Full list (11)](Contents#stage-guides-and-design)
</details>
<details><summary><b>Other clouds</b> (10)</summary>

- [Why the clouds differ](Why-the-Clouds-Differ) (draft)
- [AWS: account preparation](Provider-AWS-Account-Preparation) (draft)
- [Azure: account preparation](Provider-Azure-Account-Preparation) (draft)
- [GCP: account preparation](Provider-GCP-Account-Preparation) (draft)
<details><summary>The same four pieces and the cost lessons (6)</summary>

- [AWS: the same four pieces](Provider-AWS-The-Same-Four-Pieces) (draft) · [AWS: where the money goes](Provider-AWS-Cost-Lesson) (draft) · [Azure: the same four pieces](Provider-Azure-The-Same-Four-Pieces) (draft) · [Azure: where the money goes](Provider-Azure-Cost-Lesson) (draft)
- [GCP: the same four pieces](Provider-GCP-The-Same-Four-Pieces) (draft) · [GCP: where the money goes](Provider-GCP-Cost-Lesson) (draft)
</details>

- [Full list (10)](Contents#other-clouds)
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
<details><summary><b>Project process</b> (4)</summary>

- [Project status](Project-Status)
- [Repository growth](Repository-Growth)
- [Screenshots policy](Screenshots-Policy)
- [How this project is planned](How-This-Project-Is-Planned)
- [Full list (4)](Contents#project-process)
</details>
