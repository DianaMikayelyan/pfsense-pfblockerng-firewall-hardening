# pfSense pfBlockerNG Firewall Hardening

**ITSimplera Institute — Blue Team / SOC Intern Track — Week 2**
**Author:** Diana Mikayelyan

## Overview
This project hardens a pfSense firewall using the pfBlockerNG package to block malicious
and unwanted traffic at the network perimeter, and restricts administrative access to the
firewall's web interface.

## What Was Done
- Installed and configured **pfBlockerNG** on pfSense
- Implemented **GeoIP blocking** to deny traffic from a selected high-risk country
- Implemented **DNSBL (DNS Blocklist) filtering** to block known malicious domains
- Configured firewall rules to restrict **WebGUI administrative access** to authorized hosts only
- Verified all blocking rules were active and correctly ordered in the firewall rule set

## Tools Used
- pfSense (firewall/router)
- pfBlockerNG package
- VMware Workstation (lab environment)
- Kali Linux (administrative access testing)

## Documentation
Full write-up with screenshots and configuration details: `pfSense_pfBlockerNG_Documentation.docx`

## Outcome
The firewall now actively blocks traffic from a defined high-risk GeoIP region and known
malicious domains via DNSBL, while administrative access to the firewall itself is locked
down to only explicitly authorized hosts — reducing the attack surface at the network edge.
