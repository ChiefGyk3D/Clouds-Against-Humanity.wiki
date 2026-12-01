# IDS and IPS: Snort and Suricata

<!-- BEGIN GENERATED PAGE NAV top: rewritten from docs/wiki/_nav.yaml by scripts/gen_wiki_nav.py; edit the manifest, not this block -->
[Home](Home) > [Track 2: Defend and detect](Contents#track-2-defend-and-detect) > IDS and IPS: Snort and Suricata

Previous: [Packet filters compared](Packet-Filters-Compared-iptables-nftables-ufw-pf) / Next: [IDS and IPS, part 1: concepts, engines, rules and tuning](IDS-and-IPS-Snort-and-Suricata-Part-1-Concepts-Engines-Rules-and-Tuning)
<!-- END GENERATED PAGE NAV top -->

Second of four lessons in the network and host defense track. Read it after [Subnets, NAT and firewalls by hand](Subnets-NAT-and-Firewalls-By-Hand) (what a firewall rule is) and [Logs, SIEM and detection basics](Logs-SIEM-and-Detection-Basics) (what a log line, a rule and a false positive are), and alongside [Threats in plain words](Threats-in-Plain-Words) and [Security tools basics](Security-Tools-Basics-Nmap-OpenVAS-Burp-Metasploit), the page about the tools that make the traffic this page watches for.

The other three lessons in the track are [Packet filters compared: iptables, nftables, UFW and pf](Packet-Filters-Compared-iptables-nftables-ufw-pf), [File integrity and alerting: Tripwire, AIDE and Wazuh](File-Integrity-and-Alerting-Tripwire-AIDE-Wazuh) and [Rate limiting at every layer](Rate-Limiting-at-Every-Layer). Nothing on this page depends on them.

Next: [Detection, Wazuh and the landscape](Detection-and-Monitoring-Wazuh-and-the-Landscape).

> Unfamiliar word or acronym? The [Glossary](Glossary) defines it.

> **Status: the Suricata exercises were run once on Linux, offline, in a container; everything else was not.** On **2026-10-22** the author ran every Bash command and Python script in Exercises 1 to 8 ([Exercises 1 to 3](IDS-and-IPS-Snort-and-Suricata-Part-2-The-Free-Lab-Setup-and-Exercises-1-to-3#free-path-a-sensor-on-your-own-computer-offline), then [Exercises 4 to 8](IDS-and-IPS-Snort-and-Suricata-Part-3-Exercises-4-to-8-Breaking-Tuning-and-Evading#free-path-continued-exercises-4-to-8-from-the-free-path-section-of-the-original-page)) on a Debian-based Linux machine as an ordinary user, with no `sudo`, using Suricata **8.0.7** from a container image under rootless Podman (the container had no network), Python 3, `tcpdump` and `tshark`. The output pasted in those exercises is trimmed from those runs. **Not run:** every PowerShell command (written from the Podman and PowerShell documentation, marked **est.**), anything on Windows or macOS, Docker (the commands are the same shape, but I did not run them), **Snort** in any version (the Snort rule shown is **est.**), a live capture on a network interface, an in-line (IPS) setup on any machine, the Emerging Threats Open ruleset (I read its pages and license; I did not download the rules), Wazuh, pfSense, OPNsense, any cloud traffic mirror, and TLS inspection. Those parts are written from each project's own pages, listed in the [claims register](IDS-and-IPS-Snort-and-Suricata-Part-4-Live-Sensor-Threat-Model-the-Loop-and-Claims#claims-register), and say so where it matters. Versions change; trust your terminal over this page.

> **Prerequisites.** You can open a terminal and run a command ([The terminal and your first script](Terminal-and-Your-First-Script)), you know what a port, TCP and a firewall rule are ([Networking basics](Networking-Basics-for-This-Project)), and you have read what a log, a rule and a false positive are ([Logs, SIEM and detection basics](Logs-SIEM-and-Detection-Basics#rules-baselines-and-the-two-ways-to-be-wrong)). For the hands-on part: Python 3, `tcpdump` or `tshark` (to look at the capture), and Podman or rootless Docker (to run Suricata without installing it). About four hours for the reading and the free exercises (est.).

## The parts

This page is split into four parts so each stays readable. Read them in order; the text is unchanged from the single page.

1. [Concepts, engines, rules and tuning](IDS-and-IPS-Snort-and-Suricata-Part-1-Concepts-Engines-Rules-and-Tuning): What an IDS and an IPS are, where a sensor goes, Snort 2, Snort 3 and Suricata, reading a rule, rule feeds, tuning, sizing, appliances and the SIEM.
2. [The free lab setup and exercises 1 to 3](IDS-and-IPS-Snort-and-Suricata-Part-2-The-Free-Lab-Setup-and-Exercises-1-to-3): The free path: ground rules, the lab files, then Exercises 1 to 3, checking your tools, building the capture and running the rules.
3. [Exercises 4 to 8: breaking, tuning and evading](IDS-and-IPS-Snort-and-Suricata-Part-3-Exercises-4-to-8-Breaking-Tuning-and-Evading): Exercises 4 to 8: breaking the rule, tuning the false positive, reading the stats, a loopback capture and evading your own rule.
4. [The live sensor, threat model, the loop and the claims register](IDS-and-IPS-Snort-and-Suricata-Part-4-Live-Sensor-Threat-Model-the-Loop-and-Claims): The optional live sensor, how an attacker gets past a sensor, the threat model of the IDS itself, the build, break, detect loop, the checkpoint, common mistakes and the claims register.

## Exercise index

Every exercise follows predict, do, check, undo. All are free and local; Exercise 7 is optional.

- [Exercise 1: check your tools, pull the image, prove it is offline](IDS-and-IPS-Snort-and-Suricata-Part-2-The-Free-Lab-Setup-and-Exercises-1-to-3#exercise-1-check-your-tools-pull-the-image-prove-it-is-offline)
- [Exercise 2: build the capture, and read it before Suricata does](IDS-and-IPS-Snort-and-Suricata-Part-2-The-Free-Lab-Setup-and-Exercises-1-to-3#exercise-2-build-the-capture-and-read-it-before-suricata-does)
- [Exercise 3: run the rules and read the alert](IDS-and-IPS-Snort-and-Suricata-Part-2-The-Free-Lab-Setup-and-Exercises-1-to-3#exercise-3-run-the-rules-and-read-the-alert)
- [Exercise 4: break the rule, and see which breaks are loud](IDS-and-IPS-Snort-and-Suricata-Part-3-Exercises-4-to-8-Breaking-Tuning-and-Evading#exercise-4-break-the-rule-and-see-which-breaks-are-loud)
- [Exercise 5: tune the false positive](IDS-and-IPS-Snort-and-Suricata-Part-3-Exercises-4-to-8-Breaking-Tuning-and-Evading#exercise-5-tune-the-false-positive)
- [Exercise 6: read the stats](IDS-and-IPS-Snort-and-Suricata-Part-3-Exercises-4-to-8-Breaking-Tuning-and-Evading#exercise-6-read-the-stats)
- [Exercise 7 (optional): capture your own loopback traffic](IDS-and-IPS-Snort-and-Suricata-Part-3-Exercises-4-to-8-Breaking-Tuning-and-Evading#exercise-7-optional-capture-your-own-loopback-traffic)
- [Exercise 8: evade your own rule, then fix it](IDS-and-IPS-Snort-and-Suricata-Part-3-Exercises-4-to-8-Breaking-Tuning-and-Evading#exercise-8-evade-your-own-rule-then-fix-it)

<!-- BEGIN GENERATED PAGE NAV bottom: rewritten from docs/wiki/_nav.yaml by scripts/gen_wiki_nav.py; edit the manifest, not this block -->
Where you are: [Home](Home) > [Track 2: Defend and detect](Contents#track-2-defend-and-detect) > IDS and IPS: Snort and Suricata

Previous: [Packet filters compared](Packet-Filters-Compared-iptables-nftables-ufw-pf) / Next: [IDS and IPS, part 1: concepts, engines, rules and tuning](IDS-and-IPS-Snort-and-Suricata-Part-1-Concepts-Engines-Rules-and-Tuning)

In this track: [Track 2: Defend and detect](Contents#track-2-defend-and-detect), 46 pages

- Also here: [Deception and honeypots: start here](Deception-and-Honeypots-Start-Here) / [What deception is](Deception-and-Honeypots-What-Deception-Is) / [Deception safety and law](Deception-and-Honeypots-Safety-and-Law) / [Plant a canary token](Deception-and-Honeypots-Plant-a-Canary) / [Honeyfiles on a host you own](Deception-and-Honeypots-Honeyfiles-on-Your-Host) / [Deception alerts in the SIEM](Deception-and-Honeypots-Alerts-in-the-SIEM) / [Design a honeynet](Deception-and-Honeypots-Design-a-Honeynet) / [T-Pot at home](Deception-and-Honeypots-T-Pot-at-Home) / [Anatomy of a cloud honeypot](Deception-and-Honeypots-Cloud-Sensor-Anatomy) / [Cloud Cowrie for a weekend](Deception-and-Honeypots-Cloud-Cowrie-Weekend) / [Read what arrived: Cowrie logs](Deception-and-Honeypots-Read-the-Sensor-Logs)
- Network and host defense: [Packet filters compared](Packet-Filters-Compared-iptables-nftables-ufw-pf) / **IDS and IPS: Snort and Suricata** / [IDS and IPS, part 1: concepts, engines, rules and tuning](IDS-and-IPS-Snort-and-Suricata-Part-1-Concepts-Engines-Rules-and-Tuning) / [IDS and IPS, part 2: the free lab setup and exercises 1 to 3](IDS-and-IPS-Snort-and-Suricata-Part-2-The-Free-Lab-Setup-and-Exercises-1-to-3) / [IDS and IPS, part 3: exercises 4 to 8, break, tune, evade](IDS-and-IPS-Snort-and-Suricata-Part-3-Exercises-4-to-8-Breaking-Tuning-and-Evading) / [IDS and IPS, part 4: threat model, the loop, claims register](IDS-and-IPS-Snort-and-Suricata-Part-4-Live-Sensor-Threat-Model-the-Loop-and-Claims) / [File integrity and alerting](File-Integrity-and-Alerting-Tripwire-AIDE-Wazuh) / [Rate limiting at every layer](Rate-Limiting-at-Every-Layer) / [Rate limiting at every layer, part 1: words, algorithms and what to count by](Rate-Limiting-at-Every-Layer-Part-1-Words-Algorithms-and-What-to-Count-By) / [Rate limiting at every layer, part 2: each layer and the lab setup](Rate-Limiting-at-Every-Layer-Part-2-Each-Layer-and-the-Lab-Setup) / [Rate limiting at every layer, part 3: lab exercises 3 to 7](Rate-Limiting-at-Every-Layer-Part-3-Lab-Exercises-3-to-7) / [Rate limiting at every layer, part 4: quota, threat model and claims](Rate-Limiting-at-Every-Layer-Part-4-Quota-Threat-Model-and-Claims) / [Plan for failure: blast radius and assuming breach](Plan-for-Failure-Blast-Radius-and-Assuming-Breach) / [Attack surface: list, shrink, measure](Attack-Surface-List-Shrink-Measure) / [Attack surface map: layer by layer](Attack-Surface-Map-Layer-by-Layer) / [The DMZ and hardening an internet-facing host](The-DMZ-and-Hardening-a-Host-That-Faces-the-Internet) / [DMZ hardening checklist](DMZ-Hardening-Checklist)
- Detection and monitoring: [A small example: the enterprise landscape](Small-Example-Enterprise-Landscape) / [Logs, SIEM and detection basics](Logs-SIEM-and-Detection-Basics) / [Detection, Wazuh and the landscape](Detection-and-Monitoring-Wazuh-and-the-Landscape) / [Wazuh SIEM and data pipelines](Wazuh-SIEM-and-Data-Pipelines) / [Detecting Tor, I2P and VPN on a network](Detecting-and-Managing-Tor-I2P-and-VPN-on-a-Network-the-Defenders-View) / [Cloud telemetry: what and why](Cloud-Telemetry-What-and-Why) / [Multiple sites and identity](Multiple-Sites-and-Identity) / [Telemetry crosses the trust boundary](Telemetry-Crosses-the-Trust-Boundary) / [Reading a dashboard as an operator](Reading-a-Dashboard-as-an-Operator) / [Grafana basics from a blank page](Grafana-Basics-From-a-Blank-Page) / [Grafana dashboards](Grafana-Dashboards) / [Lab: synthetic multi-site monitoring stack](Lab-Demo-Monitoring-Stack) / [Build your own mini SOC](Build-Your-Own-Mini-SOC) / [Stage 2 home-side runbook](Stage-2-Home-Side-Runbook)
- Digital forensics: [DFIR toolkits and live triage](DFIR-Toolkits-and-Live-Triage-SIFT-Velociraptor-KAPE-and-the-Incident-Response-Workflow) / [Digital forensics foundations](Digital-Forensics-Foundations-Evidence-Handling-Chain-of-Custody-and-Order-of-Volatility) / [Network, log and timeline forensics](Network-Log-and-Timeline-Forensics-Packet-Captures-Logs-and-Plaso)
- Device and credential security: [Open firmware and trustworthy hardware](Open-Firmware-and-Trustworthy-Hardware-coreboot-Heads-Nitrokey-and-Vendors-That-Ship-the-Intel-ME-Disabled)

Related pages:

- [IDS and IPS, part 2: the free lab setup and exercises 1 to 3](IDS-and-IPS-Snort-and-Suricata-Part-2-The-Free-Lab-Setup-and-Exercises-1-to-3)
- [IDS and IPS, part 3: exercises 4 to 8, break, tune, evade](IDS-and-IPS-Snort-and-Suricata-Part-3-Exercises-4-to-8-Breaking-Tuning-and-Evading)
- [IDS and IPS, part 4: threat model, the loop, claims register](IDS-and-IPS-Snort-and-Suricata-Part-4-Live-Sensor-Threat-Model-the-Loop-and-Claims)
- [File integrity and alerting](File-Integrity-and-Alerting-Tripwire-AIDE-Wazuh)
<!-- END GENERATED PAGE NAV bottom -->
