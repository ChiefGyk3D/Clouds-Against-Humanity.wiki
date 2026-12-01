# DMZ hardening checklist: one page to print

<!-- BEGIN GENERATED PAGE NAV top: rewritten from docs/wiki/_nav.yaml by scripts/gen_wiki_nav.py; edit the manifest, not this block -->
[Home](Home) > [Track 2: Defend and detect](Contents#track-2-defend-and-detect) > DMZ hardening checklist

Previous: [The DMZ and hardening an internet-facing host](The-DMZ-and-Hardening-a-Host-That-Faces-the-Internet) / Next: [Deception and honeypots: start here](Deception-and-Honeypots-Start-Here)
<!-- END GENERATED PAGE NAV top -->

Reference card for [The DMZ, and hardening a host that faces the internet](The-DMZ-and-Hardening-a-Host-That-Faces-the-Internet). Read the lesson first; this page only lists. Every row comes from the lesson or from the file it cites, and each row names the repository check that covers it, or says **none**.

> **Status: unverified draft, written from reading on 2026-10-30.** The public edge is **design only**: `stacks/50-edge` and `modules/edge-host` are written and tested with mocked providers, the switch is off, the stage is **not approved**, and nothing has run on a real machine (`docs/stages/05-edge.md`). A passing check below shows that the repository declares a control. It does not show that a running host has it. Not yet reviewed by the maintainer.

## Build checklist

Tick a box when you have verified the item on your own host. "Status" is the edge's status in this project: **built, not applied**, or **design**.

| Done | Item | Status | The check in this repository |
|---|---|---|---|
| [ ] | Host firewall is default-drop on input, behind the cloud firewall, with the same port list | Built, not applied | `tests/test_edge_stack.py::test_the_host_firewall_is_default_drop_and_mirrors_the_cloud_firewall_input`; `no_ports_means_no_accept_rules_and_a_default_drop_table` in `modules/edge-host/tests/edge-host.tftest.hcl` |
| [ ] | No SSH and no admin user; root password locked | Built, not applied | `tests/test_edge_stack.py::test_the_droplet_has_no_admin_path`; `the_user_data_has_no_ssh_path` in the module tests |
| [ ] | Automatic security updates, with a staggered reboot time | Built, not applied | `tests/test_edge_stack.py::test_reboot_slots_are_unique_staggered_and_clear_of_the_connectors`; `the_reboot_time_defaults_to_the_services_slot_in_eastern` in the module tests |
| [ ] | Only the packages the host needs; no daemon on first boot | Built, not applied | `tests/test_edge_stack.py::test_the_cloud_init_installs_only_os_packages_and_no_service`; `no_service_is_installed` in the module tests |
| [ ] | Open only the ports the service needs; no IPv6 inbound | Built, not applied | `every_public_inbound_rule_is_ipv4_only` and `enabled_opens_reticulum_and_mqtt_only_so_i2pd_and_iperf3_stay_closed` in `stacks/50-edge/tests/edge.tftest.hcl`; `tests/test_ipv6_closed.py` |
| [ ] | Block outbound traffic to the metadata endpoint for non-root users | Built, not applied | **None.** The template has it (`modules/edge-host/cloud-init.yaml.tftpl`); no test names it |
| [ ] | No secret in the first-boot data; rendered user-data never an output | Built, not applied | `tests/test_edge_stack.py::test_the_user_data_carries_no_secret_shaped_field` and `test_the_user_data_is_never_an_output` |
| [ ] | Each service runs as its own unprivileged user, sandboxed | Design | **None.** No service exists (design section 4.4) |
| [ ] | Rate and storage caps on what each service accepts | Design, open blocker | **None.** The design waits on a stated Reticulum rate cap (design section 5.7) |
| [ ] | Outbound rules chosen on purpose, per user | Design (proposal) | **None.** The module's host firewall filters input only (design section 4.6.2) |
| [ ] | File integrity checks on files that should never change | Recommendation | **None.** The design names no integrity tool for the edge |
| [ ] | Logs copied off the host as written, to a place the host cannot rewrite | Design | **None.** The edge sends no logs (`docs/stages/05-edge.md` section 4) |

## What to log

| Log | Status for the edge |
|---|---|
| Firewall drops and new outbound connections | Design. **None** configured in this repository |
| Each service's own log | Design. No service exists |
| System journal and audit log (service starts and stops, writes to watched files) | Not configured for the edge; the connectors' opt-in version is in `modules/twingate-bootstrap/cloud-init.yaml.tftpl` |
| A version report, so a missed patch is visible | Design (design section 3.5) |
| Update and reboot results | Nothing logs them that the lesson found |

## What should alert

| Event | Action | Status |
|---|---|---|
| Any login of any kind | Alert. Treat the host as suspect and rebuild | Recommendation |
| A change to the firewall script, update configuration or account files | Alert | Recommendation |
| A new outbound destination from a daemon that had none | Alert | Alert is a recommendation; the rules are design |
| The host firewall table is missing | Alert | Recommendation |
| The measurement path shows the edge is down | Alert (ntfy) | Design (design section 3.5, risk 7) |
| Storage for a service nears its cap (design proposes 80 percent for `lxmd`) | Alert | Design; thresholds not measured |
| Traffic or transfer near the monthly cap (design proposes 80 percent) | Alert on a threshold | Design; thresholds not measured |
| A rebuild that was scheduled does not happen | Alert | Lesson table: a finished rebuild is log only; the missed one is the alert |

**Noise, do not page:** a port scan or a failed connection to a closed port. Count it and graph it.

**Not a log alert:** a provider abuse notice. A person reads the abuse inbox on a calendar (design section 3.5, risk 4).

For every alert, write down who gets it, what it means and what to do next. On an immutable host the usual answer is to preserve the logs that already left the machine and rebuild from code, not repair. No complete route from log to person exists yet for the edge, so none is described here.

Back to the lesson: [The DMZ, and hardening a host that faces the internet](The-DMZ-and-Hardening-a-Host-That-Faces-the-Internet). Related: [Droplet hardening](Droplet-Hardening).

<!-- BEGIN GENERATED PAGE NAV bottom: rewritten from docs/wiki/_nav.yaml by scripts/gen_wiki_nav.py; edit the manifest, not this block -->
Where you are: [Home](Home) > [Track 2: Defend and detect](Contents#track-2-defend-and-detect) > DMZ hardening checklist

Previous: [The DMZ and hardening an internet-facing host](The-DMZ-and-Hardening-a-Host-That-Faces-the-Internet) / Next: [Deception and honeypots: start here](Deception-and-Honeypots-Start-Here)

In this track: [Track 2: Defend and detect](Contents#track-2-defend-and-detect), 46 pages

- Also here: [Deception and honeypots: start here](Deception-and-Honeypots-Start-Here) / [What deception is](Deception-and-Honeypots-What-Deception-Is) / [Deception safety and law](Deception-and-Honeypots-Safety-and-Law) / [Plant a canary token](Deception-and-Honeypots-Plant-a-Canary) / [Honeyfiles on a host you own](Deception-and-Honeypots-Honeyfiles-on-Your-Host) / [Deception alerts in the SIEM](Deception-and-Honeypots-Alerts-in-the-SIEM) / [Design a honeynet](Deception-and-Honeypots-Design-a-Honeynet) / [T-Pot at home](Deception-and-Honeypots-T-Pot-at-Home) / [Anatomy of a cloud honeypot](Deception-and-Honeypots-Cloud-Sensor-Anatomy) / [Cloud Cowrie for a weekend](Deception-and-Honeypots-Cloud-Cowrie-Weekend) / [Read what arrived: Cowrie logs](Deception-and-Honeypots-Read-the-Sensor-Logs)
- Network and host defense: [Packet filters compared](Packet-Filters-Compared-iptables-nftables-ufw-pf) / [IDS and IPS: Snort and Suricata](IDS-and-IPS-Snort-and-Suricata) / [IDS and IPS, part 1: concepts, engines, rules and tuning](IDS-and-IPS-Snort-and-Suricata-Part-1-Concepts-Engines-Rules-and-Tuning) / [IDS and IPS, part 2: the free lab setup and exercises 1 to 3](IDS-and-IPS-Snort-and-Suricata-Part-2-The-Free-Lab-Setup-and-Exercises-1-to-3) / [IDS and IPS, part 3: exercises 4 to 8, break, tune, evade](IDS-and-IPS-Snort-and-Suricata-Part-3-Exercises-4-to-8-Breaking-Tuning-and-Evading) / [IDS and IPS, part 4: threat model, the loop, claims register](IDS-and-IPS-Snort-and-Suricata-Part-4-Live-Sensor-Threat-Model-the-Loop-and-Claims) / [File integrity and alerting](File-Integrity-and-Alerting-Tripwire-AIDE-Wazuh) / [Rate limiting at every layer](Rate-Limiting-at-Every-Layer) / [Rate limiting at every layer, part 1: words, algorithms and what to count by](Rate-Limiting-at-Every-Layer-Part-1-Words-Algorithms-and-What-to-Count-By) / [Rate limiting at every layer, part 2: each layer and the lab setup](Rate-Limiting-at-Every-Layer-Part-2-Each-Layer-and-the-Lab-Setup) / [Rate limiting at every layer, part 3: lab exercises 3 to 7](Rate-Limiting-at-Every-Layer-Part-3-Lab-Exercises-3-to-7) / [Rate limiting at every layer, part 4: quota, threat model and claims](Rate-Limiting-at-Every-Layer-Part-4-Quota-Threat-Model-and-Claims) / [Plan for failure: blast radius and assuming breach](Plan-for-Failure-Blast-Radius-and-Assuming-Breach) / [Attack surface: list, shrink, measure](Attack-Surface-List-Shrink-Measure) / [Attack surface map: layer by layer](Attack-Surface-Map-Layer-by-Layer) / [The DMZ and hardening an internet-facing host](The-DMZ-and-Hardening-a-Host-That-Faces-the-Internet) / **DMZ hardening checklist**
- Detection and monitoring: [A small example: the enterprise landscape](Small-Example-Enterprise-Landscape) / [Logs, SIEM and detection basics](Logs-SIEM-and-Detection-Basics) / [Detection, Wazuh and the landscape](Detection-and-Monitoring-Wazuh-and-the-Landscape) / [Wazuh SIEM and data pipelines](Wazuh-SIEM-and-Data-Pipelines) / [Detecting Tor, I2P and VPN on a network](Detecting-and-Managing-Tor-I2P-and-VPN-on-a-Network-the-Defenders-View) / [Cloud telemetry: what and why](Cloud-Telemetry-What-and-Why) / [Multiple sites and identity](Multiple-Sites-and-Identity) / [Telemetry crosses the trust boundary](Telemetry-Crosses-the-Trust-Boundary) / [Reading a dashboard as an operator](Reading-a-Dashboard-as-an-Operator) / [Grafana basics from a blank page](Grafana-Basics-From-a-Blank-Page) / [Grafana dashboards](Grafana-Dashboards) / [Lab: synthetic multi-site monitoring stack](Lab-Demo-Monitoring-Stack) / [Build your own mini SOC](Build-Your-Own-Mini-SOC) / [Stage 2 home-side runbook](Stage-2-Home-Side-Runbook)
- Digital forensics: [DFIR toolkits and live triage](DFIR-Toolkits-and-Live-Triage-SIFT-Velociraptor-KAPE-and-the-Incident-Response-Workflow) / [Digital forensics foundations](Digital-Forensics-Foundations-Evidence-Handling-Chain-of-Custody-and-Order-of-Volatility) / [Network, log and timeline forensics](Network-Log-and-Timeline-Forensics-Packet-Captures-Logs-and-Plaso)
- Device and credential security: [Open firmware and trustworthy hardware](Open-Firmware-and-Trustworthy-Hardware-coreboot-Heads-Nitrokey-and-Vendors-That-Ship-the-Intel-ME-Disabled)

Related pages:

- [Attack surface map: layer by layer](Attack-Surface-Map-Layer-by-Layer)
- [Attack surface: list, shrink, measure](Attack-Surface-List-Shrink-Measure)
- [Plan for failure: blast radius and assuming breach](Plan-for-Failure-Blast-Radius-and-Assuming-Breach)
- [Rate limiting at every layer, part 4: quota, threat model and claims](Rate-Limiting-at-Every-Layer-Part-4-Quota-Threat-Model-and-Claims)
<!-- END GENERATED PAGE NAV bottom -->
