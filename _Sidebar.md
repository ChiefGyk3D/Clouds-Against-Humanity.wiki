**[Home](Home)** | **[Reading order](Reading-Order)** | **[Why this exists](Why-This-Exists)** | **[Give feedback](Give-Feedback-and-Open-an-Issue)**

<details open>
<summary><b>Core path: read in this order</b></summary>

1. [Start here if you are new](Start-Here-If-You-Are-New)
2. [What is the cloud](What-Is-the-Cloud)
3. [Networking basics](Networking-Basics-for-This-Project)
    - Side page: [How a web request works](How-a-Web-Request-Works)
    - Foundations side page: [DNS, Cloudflare and hosting your own website](DNS-Cloudflare-and-Hosting-Your-Own-Website)
    - Foundations side page: [Subnets, NAT and firewalls by hand](Subnets-NAT-and-Firewalls-By-Hand)
    - Foundations side page: [Behind a CDN: real client IPs, why an IP is a weak identifier, and OSI basics](Behind-a-CDN-Real-Client-IPs-and-OSI-Basics)
    - Foundations side page: [Packet filters compared: iptables, nftables, UFW, pf](Packet-Filters-Compared-iptables-nftables-ufw-pf)
    - Foundations side page: [Rate limiting at every layer](Rate-Limiting-at-Every-Layer)
    - Foundations side page: [IPv6: why adoption is slow, why this project is IPv4-only, and how to handle it safely](IPv6-Adoption-and-Handling-It-Safely)
4. [Identity, secrets, zero trust](Identity-Secrets-and-Zero-Trust-Basics)
    - Foundations side page: [Plan for failure: blast radius and assuming breach](Plan-for-Failure-Blast-Radius-and-Assuming-Breach)
    - Side page: [APIs and tokens from zero](APIs-and-Tokens-From-Zero)
    - Side page: [Hashing, encryption and keys](Hashing-Encryption-and-Keys)
    - Side page: [Cross-tenant data flows, governance, retention and DLP](Cross-Tenant-Data-Governance-Retention-and-DLP)
    - Foundations side page: [Enterprise identity: SSO, SAML and OIDC](Enterprise-Identity-SSO-SAML-OIDC)
5. [Infrastructure as code](What-Is-Infrastructure-as-Code)
    - Foundations side page: [Data formats and config files: JSON, YAML, HCL](Data-Formats-JSON-YAML-HCL)
    - Foundations side page: [Build and destroy a bunch: one stack per service](Build-and-Destroy-Stack-Per-Service)
    - Foundations side page: [OpenTofu from zero: init, plan, apply, destroy](OpenTofu-From-Zero)
6. [Git and pull requests](Git-GitHub-and-Pull-Requests)
    - Side page: [Git from zero: your first change](Git-From-Zero)
    - Foundations side page: [The terminal and your first script](Terminal-and-Your-First-Script)
7. [Containers and Docker (optional)](Containers-and-Docker-Basics)
    - Side page: [Linux for enterprise beginners](Linux-for-Enterprise-Beginners)
    - Foundations side page: [Windows, Active Directory and macOS in the enterprise](Windows-Active-Directory-and-macOS-in-the-Enterprise)
    - Foundations side page: [Virtual machines, containers and cloud service models](Virtual-Machines-Containers-and-Cloud-Service-Models)
    - Foundations side page: [LAMP and LEMP from zero: web server, PHP runtime, database](LAMP-and-LEMP-From-Zero)
8. [How money works](How-Money-Works-in-the-Cloud)
9. [Enterprise habits](Enterprise-Engineering-Habits)
    - Foundations side page: [Working in a company: tickets, change, on-call, documentation](Working-in-a-Company-Tickets-Change-On-Call-and-Documentation)
10. [Architecture overview](Architecture-Overview)
11. [Why ZTNA and not a VPN](Why-ZTNA-Not-a-VPN)
    - Side page: [Zero trust at home: two connectors and failover](Zero-Trust-at-Home-Two-Connectors-and-Failover)
    - Foundations side page: [Threats in plain words](Threats-in-Plain-Words)
    - Foundations side page: [Email security: DNS records, gateways, API-driven protection, and running your own server](Email-Security-DNS-Gateways-and-API-Driven-Protection)
    - Foundations side page: [Red and blue as yin and yang, and choosing your lab OS](Red-and-Blue-Yin-and-Yang-and-Your-Lab-OS)
12. [Twingate](Twingate)
    - Side page: [Twingate service accounts in CAH](Twingate-Service-Accounts-in-CAH)
13. [DigitalOcean network and firewalls](DigitalOcean-Network-and-Firewalls)
    - Side page: [Why not private droplets (yet)](Why-Not-Private-Droplets-Yet)
14. [Droplet hardening](Droplet-Hardening)
    - Foundations side page: [Backups, recovery and patching](Backups-Recovery-and-Patching)
    - Foundations side page: [First hour on a new system: updates and a baseline](First-Hour-on-a-New-System-Updates-and-Baseline)
    - Foundations side page: [WordPress and PHP security, WAFs and static sites](WordPress-and-PHP-Security-WAF-and-Static-Sites)
15. [OpenTofu, stacks and modules](OpenTofu-Stacks-and-Modules)
    - Foundations side page: [OpenTofu plans, state, drift and recovery](Plans-State-Drift-and-Recovery)
16. [Spacelift](Spacelift)
    - Foundations side page: [Spacelift from zero](Spacelift-From-Zero)
17. [Doppler and secrets](Doppler-and-Secrets)
    - Foundations side page: [Secrets from day one: a password manager, Doppler for every asset, and the .env rules](Secrets-From-Day-One)
18. [CI, tests and the cost gate](CI-Tests-and-Cost-Gate)
19. [Threat model](Threat-Model)
20. [Lessons learned](Lessons-Learned)
21. [Roadmap](Roadmap)

</details>

<details>
<summary><b>Track: build it yourself</b></summary>

- [Fork, private stacks, the pipeline](Fork-Private-Stacks-and-the-Pipeline)
- [Labs: break it on purpose](Labs-Break-It-on-Purpose)
- [Build it: zero accounts to stage 1](Build-It-From-Zero-Accounts-to-Stage-1)
- [Teardown checklist](Teardown-Checklist)
- [Settings reference](Settings-Reference)
- [Variables, tfvars and secrets](Variables-Tfvars-and-Secrets)

</details>

<details>
<summary><b>Track: understand the design</b></summary>

- [Why I picked these tools](Why-I-Picked-These-Tools)
- [Terraform reference](Terraform-Reference)
- [From commit to pipeline](From-Commit-to-Pipeline)
- [Trace one change end to end](Trace-One-Change-End-to-End)

The rest of this track is on the core path; see [Reading order](Reading-Order#understand-the-design).

</details>

<details>
<summary><b>Track: security and threat modeling</b></summary>

- [Threat model exercise](Threat-Model-Exercise)
- [Threat Dragon exercise](Threat-Dragon-Exercise)
- [Threat frameworks: STRIDE, ATT&CK, ATLAS](Threat-Frameworks-STRIDE-ATTACK-ATLAS)
    - Side page: [Security tools basics: Nmap, OpenVAS, Burp, Metasploit](Security-Tools-Basics-Nmap-OpenVAS-Burp-Metasploit)
- [Troubleshooting index](Troubleshooting-Index)

The [Threat model](Threat-Model) is core step 19.

</details>

<details>
<summary><b>Track: detection and monitoring</b></summary>

- [A small example: the enterprise landscape](Small-Example-Enterprise-Landscape)
- [Detection, Wazuh and the landscape](Detection-and-Monitoring-Wazuh-and-the-Landscape)
    - Foundations side page: [Logs, SIEM and detection basics](Logs-SIEM-and-Detection-Basics)
    - Side page: [File integrity and alerting: Tripwire, AIDE, Wazuh FIM, auditd, fail2ban](File-Integrity-and-Alerting-Tripwire-AIDE-Wazuh)
    - Foundations side page: [IDS and IPS: Snort and Suricata](IDS-and-IPS-Snort-and-Suricata)
    - Side page: [Deception and honeypots: start here](Deception-and-Honeypots-Start-Here)
        - [What deception is](Deception-and-Honeypots-What-Deception-Is)
        - [Deception safety and law](Deception-and-Honeypots-Safety-and-Law)
        - [Plant a canary token](Deception-and-Honeypots-Plant-a-Canary)
        - [Honeyfiles on a host you own](Deception-and-Honeypots-Honeyfiles-on-Your-Host)
        - [Deception alerts in the SIEM](Deception-and-Honeypots-Alerts-in-the-SIEM)
        - [Design a honeynet](Deception-and-Honeypots-Design-a-Honeynet)
        - [T-Pot at home](Deception-and-Honeypots-T-Pot-at-Home)
        - [Anatomy of a cloud honeypot](Deception-and-Honeypots-Cloud-Sensor-Anatomy)
        - [Cloud Cowrie for a weekend](Deception-and-Honeypots-Cloud-Cowrie-Weekend)
        - [Read what arrived: Cowrie logs](Deception-and-Honeypots-Read-the-Sensor-Logs)
- [Cloud telemetry: what and why (unverified draft)](Cloud-Telemetry-What-and-Why)
- [Multiple sites and identity (unverified draft)](Multiple-Sites-and-Identity)
- [Telemetry crosses the trust boundary (unverified draft)](Telemetry-Crosses-the-Trust-Boundary)
- [Reading a dashboard as an operator (unverified draft)](Reading-a-Dashboard-as-an-Operator)
- [Build your own mini SOC (unverified draft)](Build-Your-Own-Mini-SOC)
- [Stage 2 home-side runbook (unverified draft)](Stage-2-Home-Side-Runbook)
- [Grafana dashboards (unverified draft)](Grafana-Dashboards)
- [Lab: synthetic multi-site monitoring stack](Lab-Demo-Monitoring-Stack)

</details>

<details>
<summary><b>Enterprise context</b></summary>

- [Enterprise networks: campus, branch, data center, cloud](Enterprise-Networks-Campus-Branch-Datacenter-Cloud)
- [Enterprise infrastructure differences](Enterprise-Infrastructure-Differences)
- [WordPress at scale: CDN, WAF, caching and CI](WordPress-at-Scale-CDN-WAF-and-CI)
- [Enterprise change management for beginners (not used here)](Enterprise-Change-Management-for-Beginners)
- [Enterprise identity and secrets at scale](Enterprise-Identity-and-Secrets-at-Scale)
- [Careers, roles and what to learn next](Careers-Roles-and-What-to-Learn-Next)

</details>

<details>
<summary><b>Track: other clouds (unverified drafts)</b></summary>

- [Why the clouds differ](Why-the-Clouds-Differ)
- [AWS: account preparation](Provider-AWS-Account-Preparation)
- [AWS: the same four pieces](Provider-AWS-The-Same-Four-Pieces)
- [AWS: where the money goes](Provider-AWS-Cost-Lesson)
- [Azure: account preparation](Provider-Azure-Account-Preparation)
- [Azure: the same four pieces](Provider-Azure-The-Same-Four-Pieces)
- [Azure: where the money goes](Provider-Azure-Cost-Lesson)
- [GCP: account preparation](Provider-GCP-Account-Preparation)
- [GCP: the same four pieces](Provider-GCP-The-Same-Four-Pieces)
- [GCP: where the money goes](Provider-GCP-Cost-Lesson)

</details>

<details>
<summary><b>Reference and operator guides</b></summary>

- [Glossary](Glossary)
- [Troubleshooting index](Troubleshooting-Index)
- [Settings reference](Settings-Reference)
- [Project status](Project-Status)
- [Repository growth](Repository-Growth)
- [Terraform reference](Terraform-Reference)
- [Give feedback and open an issue](Give-Feedback-and-Open-an-Issue)
- [How this project is planned](How-This-Project-Is-Planned)
- [Screenshots policy](Screenshots-Policy)
- [Stage 0 guide](https://github.com/ChiefGyk3D/Clouds-Against-Humanity/blob/main/docs/stages/00-foundation.md)
- [Stage 1 guide](https://github.com/ChiefGyk3D/Clouds-Against-Humanity/blob/main/docs/stages/01-access.md)
- [Secrets runbook](https://github.com/ChiefGyk3D/Clouds-Against-Humanity/blob/main/docs/spacelift-secrets.md)
- [Cost](https://github.com/ChiefGyk3D/Clouds-Against-Humanity/blob/main/docs/cost.md)

</details>
