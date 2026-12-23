# Bare-Metal Linux & Windows Fleet Provisioning

## Objective
Automate provisioning and lifecycle management for a small cross-platform fleet, from a blank bootable machine through inventory, configuration, monitoring and documented changes.

## Source coverage
- projects.docx, pp. 2–4, 8–9: PXE, Kickstart/FAI, Foreman/Cobbler, PowerShell, Ansible/Salt
- goasl.docx, pp. 1, 3–5: PXE, preseed, iDRAC/iLO, NetBox, Icinga2, Puppet, Jira/Confluence

## Prerequisites
None beyond basic Linux and Git familiarity.

## Technology stack
- QEMU/KVM or physical servers; PXE/iPXE, DHCP/TFTP/HTTP
- Foreman or Cobbler; Kickstart (RHEL family) and preseed for compatible Debian installers or supported autoinstall equivalents
- Ansible, Python, Bash, PowerShell; optional Puppet/SaltStack comparison
- NetBox, GitHub Actions or Jenkins, Icinga2/Grafana/ELK; Jira/Confluence or local equivalents
- Windows Server evaluation VM, AD/DNS and scripted management

## Proposed architecture
A private provisioning network contains a boot server, inventory service, two Linux nodes and optional Windows Server VM. Inventory drives install templates and configuration roles; CI validates changes before an operator applies them.

## Implementation checklist
- [ ] Define host naming, IP/VLAN layout, inventory fields, hardware IDs and lifecycle statuses in NetBox.
- [ ] Set up isolated DHCP/PXE/iPXE services and install a Linux node unattended via Kickstart; add a Debian-family template.
- [ ] Rebuild a wiped test node and validate repeatability; add Ansible roles for users, packages, SSH, firewall, logging and tuning.
- [ ] Automate selected Windows Server tasks in PowerShell: local users, services, scheduled jobs, and AD groups/GPO in your lab domain.
- [ ] Write a Bash/Python preflight checker and a cross-platform inventory/compliance report.
- [ ] Configure Icinga2 or equivalent availability checks, centralized logs and alert routing.
- [ ] Use GitHub Actions/Jenkins for template linting, playbook dry runs and tests; create a change-ticket/runbook workflow.
- [ ] Optional: reproduce one role in Puppet or SaltStack; compare operational trade-offs.
- [ ] Where hardware is available, practice safe rack/cable labeling, NIC installation and remote console/power management via iDRAC/iLO; otherwise document a virtual equivalent and hardware gap.

## Performance, reliability and validation
- [ ] Rebuild two machines from scratch and measure time-to-ready and operator interventions.
- [ ] Run automation twice and verify idempotence; detect deliberate configuration drift.
- [ ] Test a failed install, misconfigured DNS and unavailable service; use logs to recover.
- [ ] Verify least-privilege access, isolated DHCP, inventory consistency and monitoring alerts.

## Learning outcomes
- Enterprise Linux administration across RHEL/Debian, network boot, Windows automation and AD basics.
- Infrastructure inventory, configuration management, CI and operational discipline.
- Hardware lifecycle, remote management and change/incident documentation.

## Deliverables
- [ ] PXE/install templates, NetBox inventory export, Ansible roles, PowerShell scripts and CI workflow.
- [ ] Provisioning diagram, time-to-ready comparison and recovery runbook.

## Scope and constraints
VM-first; use only an isolated DHCP domain. Windows licensing and real remote-management hardware are optional dependencies. Do not represent simulated hardware tasks as physical experience.

## Definition of done
Complete the core checklist, commit the implementation and reproducible setup, and publish actual test results (including failures and limitations). Mark optional work explicitly as completed, deferred, or blocked; do not claim unmeasured improvements.
