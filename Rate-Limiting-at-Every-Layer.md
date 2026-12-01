# Rate limiting at every layer: deciding what to count, and where

<!-- BEGIN GENERATED PAGE NAV top: rewritten from docs/wiki/_nav.yaml by scripts/gen_wiki_nav.py; edit the manifest, not this block -->
[Home](Home) > [Track 2: Defend and detect](Contents#track-2-defend-and-detect) > Rate limiting at every layer

Previous: [File integrity and alerting](File-Integrity-and-Alerting-Tripwire-AIDE-Wazuh) / Next: [Rate limiting at every layer, part 1: words, algorithms and what to count by](Rate-Limiting-at-Every-Layer-Part-1-Words-Algorithms-and-What-to-Count-By)
<!-- END GENERATED PAGE NAV top -->

Lesson D4, the last of four lessons on network and host defense. Read it after [Subnets, NAT and firewalls by hand](Subnets-NAT-and-Firewalls-By-Hand) and [APIs and tokens from zero](APIs-and-Tokens-From-Zero), because it uses their words (NAT, firewall, `429`, token, scope). It is written to be read after [How a web request works](How-a-Web-Request-Works) too, since that page names the CDN, the proxy and the load balancer that this page tells apart. The other three lessons in the track are [Packet filters compared: iptables, nftables, UFW and pf](Packet-Filters-Compared-iptables-nftables-ufw-pf), [IDS and IPS: Snort and Suricata](IDS-and-IPS-Snort-and-Suricata) and [File integrity and alerting: Tripwire, AIDE and Wazuh](File-Integrity-and-Alerting-Tripwire-AIDE-Wazuh). This page does not depend on them.

Next: [Detection, Wazuh and the landscape](Detection-and-Monitoring-Wazuh-and-the-Landscape).

> Unfamiliar word or acronym? The [Glossary](Glossary) defines it.

> **Status: the algorithm demos, the Nginx container lab, the namespace firewall lab and the per-key quota demo were run on Linux; the PowerShell, Docker, macOS and Windows versions, the Cloudflare rule and the DNS, HAProxy and fail2ban snippets were not run.** On **2026-10-22** the author ran every Bash and Python command in the free path on a Debian-based Linux machine with Python 3.13, curl 8.21.0, Podman 5.4.2 (rootless), the `nginx:1.30.6-alpine` image and nftables 1.1.3, and pasted trimmed output from those runs. **Not run:** every PowerShell script (there was no PowerShell on the machine; they are written from Microsoft's documentation and marked **est.**), anything on Docker, Docker Desktop, macOS or Windows, the optional own-account path, and the configuration snippets for HAProxy, BIND, Unbound and fail2ban (they are read from each project's manual and are examples of shape, not tested setups). Vendor and standards claims were read on **2026-10-22**; the [claims register](Rate-Limiting-at-Every-Layer-Part-4-Quota-Threat-Model-and-Claims#claims-register) says what was read and what was run. Anything not in that register is general knowledge and marked **est.** where it matters. Rate limiting is a place where products change plan limits and defaults often, so treat every number taken from a vendor page as a snapshot.

> **Prerequisites.** A terminal and `curl` ([The terminal and your first script](Terminal-and-Your-First-Script)); Python 3 for the demos. For the Nginx lab, Podman or Docker on a machine you own. For the namespace lab, Linux. You do not need an account, a domain or any money. About 2 hours for the reading and the free exercises (est.).

## The parts

This page is split into four parts so each stays readable. Read them in order; the text is unchanged from the single page.

1. [Words, algorithms and what to count by](Rate-Limiting-at-Every-Layer-Part-1-Words-Algorithms-and-What-to-Count-By): The words, the algorithms with Exercise 1, and what to count by with Exercise 2.
2. [Each layer, and the lab setup](Rate-Limiting-at-Every-Layer-Part-2-Each-Layer-and-the-Lab-Setup): What to do at each level, the cost and the observability, then the free lab setup.
3. [Lab exercises 3 to 7](Rate-Limiting-at-Every-Layer-Part-3-Lab-Exercises-3-to-7): Exercises 3 to 7 on the lab: 429 and Retry-After, connections, spoofing, the evidence and the firewall layer.
4. [Quota, threat model and claims](Rate-Limiting-at-Every-Layer-Part-4-Quota-Threat-Model-and-Claims): Exercise 8, your own accounts, build, break and defend, the threat model, the checkpoint, the mistakes and the claims register.

## Exercise index

Every exercise follows predict, do, check, undo. All are free and local.

- [Exercise 1: run all four and watch the burst](Rate-Limiting-at-Every-Layer-Part-1-Words-Algorithms-and-What-to-Count-By#exercise-1-run-all-four-and-watch-the-burst)
- [Exercise 2: count by the wrong key and see who gets hurt](Rate-Limiting-at-Every-Layer-Part-1-Words-Algorithms-and-What-to-Count-By#exercise-2-count-by-the-wrong-key-and-see-who-gets-hurt)
- [Exercise 3: a client that sees 429 and Retry-After](Rate-Limiting-at-Every-Layer-Part-3-Lab-Exercises-3-to-7#exercise-3-a-client-that-sees-429-and-retry-after)
- [Exercise 4: connections, not requests](Rate-Limiting-at-Every-Layer-Part-3-Lab-Exercises-3-to-7#exercise-4-connections-not-requests)
- [Exercise 5: spoof `X-Forwarded-For`, then fix it](Rate-Limiting-at-Every-Layer-Part-3-Lab-Exercises-3-to-7#exercise-5-spoof-x-forwarded-for-then-fix-it)
- [Exercise 6: read the evidence, then try the limit safely](Rate-Limiting-at-Every-Layer-Part-3-Lab-Exercises-3-to-7#exercise-6-read-the-evidence-then-try-the-limit-safely)
- [Exercise 7: the firewall layer, in a private namespace](Rate-Limiting-at-Every-Layer-Part-3-Lab-Exercises-3-to-7#exercise-7-the-firewall-layer-in-a-private-namespace)
- [Exercise 8: a token bucket per API key, with a quota](Rate-Limiting-at-Every-Layer-Part-4-Quota-Threat-Model-and-Claims#exercise-8-a-token-bucket-per-api-key-with-a-quota)

<!-- BEGIN GENERATED PAGE NAV bottom: rewritten from docs/wiki/_nav.yaml by scripts/gen_wiki_nav.py; edit the manifest, not this block -->
Where you are: [Home](Home) > [Track 2: Defend and detect](Contents#track-2-defend-and-detect) > Rate limiting at every layer

Previous: [File integrity and alerting](File-Integrity-and-Alerting-Tripwire-AIDE-Wazuh) / Next: [Rate limiting at every layer, part 1: words, algorithms and what to count by](Rate-Limiting-at-Every-Layer-Part-1-Words-Algorithms-and-What-to-Count-By)

In this track: [Track 2: Defend and detect](Contents#track-2-defend-and-detect), 46 pages

- Also here: [Deception and honeypots: start here](Deception-and-Honeypots-Start-Here) / [What deception is](Deception-and-Honeypots-What-Deception-Is) / [Deception safety and law](Deception-and-Honeypots-Safety-and-Law) / [Plant a canary token](Deception-and-Honeypots-Plant-a-Canary) / [Honeyfiles on a host you own](Deception-and-Honeypots-Honeyfiles-on-Your-Host) / [Deception alerts in the SIEM](Deception-and-Honeypots-Alerts-in-the-SIEM) / [Design a honeynet](Deception-and-Honeypots-Design-a-Honeynet) / [T-Pot at home](Deception-and-Honeypots-T-Pot-at-Home) / [Anatomy of a cloud honeypot](Deception-and-Honeypots-Cloud-Sensor-Anatomy) / [Cloud Cowrie for a weekend](Deception-and-Honeypots-Cloud-Cowrie-Weekend) / [Read what arrived: Cowrie logs](Deception-and-Honeypots-Read-the-Sensor-Logs)
- Network and host defense: [Packet filters compared](Packet-Filters-Compared-iptables-nftables-ufw-pf) / [IDS and IPS: Snort and Suricata](IDS-and-IPS-Snort-and-Suricata) / [IDS and IPS, part 1: concepts, engines, rules and tuning](IDS-and-IPS-Snort-and-Suricata-Part-1-Concepts-Engines-Rules-and-Tuning) / [IDS and IPS, part 2: the free lab setup and exercises 1 to 3](IDS-and-IPS-Snort-and-Suricata-Part-2-The-Free-Lab-Setup-and-Exercises-1-to-3) / [IDS and IPS, part 3: exercises 4 to 8, break, tune, evade](IDS-and-IPS-Snort-and-Suricata-Part-3-Exercises-4-to-8-Breaking-Tuning-and-Evading) / [IDS and IPS, part 4: threat model, the loop, claims register](IDS-and-IPS-Snort-and-Suricata-Part-4-Live-Sensor-Threat-Model-the-Loop-and-Claims) / [File integrity and alerting](File-Integrity-and-Alerting-Tripwire-AIDE-Wazuh) / **Rate limiting at every layer** / [Rate limiting at every layer, part 1: words, algorithms and what to count by](Rate-Limiting-at-Every-Layer-Part-1-Words-Algorithms-and-What-to-Count-By) / [Rate limiting at every layer, part 2: each layer and the lab setup](Rate-Limiting-at-Every-Layer-Part-2-Each-Layer-and-the-Lab-Setup) / [Rate limiting at every layer, part 3: lab exercises 3 to 7](Rate-Limiting-at-Every-Layer-Part-3-Lab-Exercises-3-to-7) / [Rate limiting at every layer, part 4: quota, threat model and claims](Rate-Limiting-at-Every-Layer-Part-4-Quota-Threat-Model-and-Claims) / [Plan for failure: blast radius and assuming breach](Plan-for-Failure-Blast-Radius-and-Assuming-Breach) / [Attack surface: list, shrink, measure](Attack-Surface-List-Shrink-Measure) / [Attack surface map: layer by layer](Attack-Surface-Map-Layer-by-Layer) / [The DMZ and hardening an internet-facing host](The-DMZ-and-Hardening-a-Host-That-Faces-the-Internet) / [DMZ hardening checklist](DMZ-Hardening-Checklist)
- Detection and monitoring: [A small example: the enterprise landscape](Small-Example-Enterprise-Landscape) / [Logs, SIEM and detection basics](Logs-SIEM-and-Detection-Basics) / [Detection, Wazuh and the landscape](Detection-and-Monitoring-Wazuh-and-the-Landscape) / [Wazuh SIEM and data pipelines](Wazuh-SIEM-and-Data-Pipelines) / [Detecting Tor, I2P and VPN on a network](Detecting-and-Managing-Tor-I2P-and-VPN-on-a-Network-the-Defenders-View) / [Cloud telemetry: what and why](Cloud-Telemetry-What-and-Why) / [Multiple sites and identity](Multiple-Sites-and-Identity) / [Telemetry crosses the trust boundary](Telemetry-Crosses-the-Trust-Boundary) / [Reading a dashboard as an operator](Reading-a-Dashboard-as-an-Operator) / [Grafana basics from a blank page](Grafana-Basics-From-a-Blank-Page) / [Grafana dashboards](Grafana-Dashboards) / [Lab: synthetic multi-site monitoring stack](Lab-Demo-Monitoring-Stack) / [Build your own mini SOC](Build-Your-Own-Mini-SOC) / [Stage 2 home-side runbook](Stage-2-Home-Side-Runbook)
- Digital forensics: [DFIR toolkits and live triage](DFIR-Toolkits-and-Live-Triage-SIFT-Velociraptor-KAPE-and-the-Incident-Response-Workflow) / [Digital forensics foundations](Digital-Forensics-Foundations-Evidence-Handling-Chain-of-Custody-and-Order-of-Volatility) / [Network, log and timeline forensics](Network-Log-and-Timeline-Forensics-Packet-Captures-Logs-and-Plaso)
- Device and credential security: [Open firmware and trustworthy hardware](Open-Firmware-and-Trustworthy-Hardware-coreboot-Heads-Nitrokey-and-Vendors-That-Ship-the-Intel-ME-Disabled)

Related pages:

- [IDS and IPS, part 4: threat model, the loop, claims register](IDS-and-IPS-Snort-and-Suricata-Part-4-Live-Sensor-Threat-Model-the-Loop-and-Claims)
- [Rate limiting at every layer, part 2: each layer and the lab setup](Rate-Limiting-at-Every-Layer-Part-2-Each-Layer-and-the-Lab-Setup)
- [IDS and IPS, part 3: exercises 4 to 8, break, tune, evade](IDS-and-IPS-Snort-and-Suricata-Part-3-Exercises-4-to-8-Breaking-Tuning-and-Evading)
- [Rate limiting at every layer, part 3: lab exercises 3 to 7](Rate-Limiting-at-Every-Layer-Part-3-Lab-Exercises-3-to-7)
<!-- END GENERATED PAGE NAV bottom -->
