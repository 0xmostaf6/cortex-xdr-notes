# Cortex XDR

Study notes on Palo Alto Networks Cortex XDR, organized from a SOC Analyst perspective: platform management, case management, XQL querying, automation, runtime security, data collection, Broker VM, and advanced email security.

These notes are also published as a browsable section on GitBook: [Cortex XDR on GitBook](https://0xmostafa.gitbook.io/0xmostaf6/cortex-xdr/)

More of my work: [0xmostafa.online](https://0xmostafa.online)

Reference: [Guidelines for keeping Cortex XDR agents and content updated](https://cortex-docs.paloaltonetworks.com/cortex-xdr/protect-your-endpoints/endpoint-protection/guidelines-for-keeping-cortex-xdr-agents-and-content-updated)

## Contents

- [Platform Management](platform-management.md) — SOC challenges, Cortex portfolio (XDR/XSOAR/XSIAM/Cortex Cloud), tenants, RBAC, dashboards, reports, and compliance.
- [Case Management](case-management.md) — logs vs issues vs cases, causality view, issue attributes, scoring, response actions, Action Center, and Live Terminal.
- [Querying (XQL)](querying-xql.md) — XQL fundamentals, datasets, presets, threat hunting, detection rules, and XQL stages/syntax.
- [Automation](automation.md) — playbooks, tasks, filters, transformers, scripts, Marketplace content packs, and reducing MTTD/MTTR.
- [Runtime Security](runtime-security.md) — endpoint protection, prevention profiles, runtime security controls, and agent management.
- [Data](data.md) — data sources and collection: agents, collectors, Broker VM, and how telemetry reaches Cortex.
- [Broker VM](broker-vm.md) — Broker VM architecture, applets (Syslog, Network Mapper, Pathfinder, collectors), clustering, and operations.
- [Advanced Email Security](advanced-email-security.md) — Cortex Advanced Email Security architecture, detection engines, allow lists, and email data flow.
