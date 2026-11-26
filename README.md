# Network Tool Kit

**Version 3.4 | Standalone HTML | Enterprise & OT Networking**

[![Launch Online](https://img.shields.io/badge/Launch-Online-blue)](https://pwnren.github.io/Network-Tool-Kit/)
[![Download Offline](https://img.shields.io/badge/Download-Offline-green)](https://github.com/pwnren/Network-Tool-Kit/releases/latest)
![License](https://img.shields.io/badge/License-MIT-blue)

[![Network Tool Kit Dashboard](dashboard.png)](https://pwnren.github.io/Network-Tool-Kit/)

## Overview

Network Tool Kit is a browser based collection of utilities designed to simplify network engineering, troubleshooting, configuration development, security reviews, and maintenance validation.

Built for network engineers, network administrators, infrastructure professionals, and industrial OT environments.

The application operates directly within a web browser without requiring software installation, a dedicated server, or external libraries.

### Network Design
- IPv4 and IPv6 subnet calculators
- VLAN planning
- VRF and OSPF configuration
- P2P configuration generator
- Subnet overlap detection
- Route summarization
- DHCP scope builder
- PoE and MTU calculators

### Configuration Management
- Cisco IOS baseline builder
- Interface configuration generator
- Configuration comparison
- Color coded configuration differences
- Configuration impact analysis

### Network Troubleshooting
- Cisco log analyzer
- Interface and port analyzer
- CDP/LLDP topology generator
- IP/MAC endpoint tracer
- OSPF neighbor analyzer
- EtherChannel analyzer
- Spanning tree analyzer
- Fiber/SFP diagnostics
- Hardware health review
- Troubleshooting command library

### Security & OT
- Configuration security audit
- Cisco Software & CVE Checker
- Config Sensitive Data Remover
- OT Zone Planner
- Industrial protocol reference

### Network Operations
- Pre/post maintenance validation
- Device inventory and basic IPAM
- Project notes
- Project import/export

## Getting Started

1. Download `index.html` from this repository or select **Code → Download ZIP**.
2. Open the HTML file using Chrome, Firefox, or Microsoft Edge.
3. Select the desired tool from the navigation sidebar.
4. Enter the required information or paste network device command output.
5. Review, copy, or export the results.

No installation or administrator privileges are required for the core tools.

## Cisco Software & CVE Checker

The application provides integration with Cisco's official Software Checker and supports optional authenticated PSIRT openVuln API lookups.

Detailed API configuration, authentication, and offline JSON import instructions are included within the application.

## Privacy & Security

Core tools process information locally within the browser. Internet connectivity is only needed for optional external resources and live Cisco API requests.

Users should review all generated configurations before implementing changes in production environments.

## Contributions

Feedback, feature requests, bug reports, and contributions are welcome.

Please use sanitized configurations and command outputs when submitting issues.

## Acknowledgments

The Cisco IOS baseline builder draws from the pwnren/Cisco-IOS-Secure-Baseline-Hardening repository.

This is an independent project and is not affiliated with or endorsed by Cisco.
