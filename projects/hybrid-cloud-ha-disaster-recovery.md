# Hybrid Cloud HA, Disaster Recovery & Incident Operations

## Objective
Design a small primary/secondary cloud environment for a simulated latency-sensitive service with documented failover, recovery, monitoring, incident management and cost controls.

## Source coverage
- projects.docx, pp. 2–7: Terraform AWS/Azure, Ansible, Azure Arc, HA/DR, Kubespray/Typhoon, ITIL
- goasl.docx, pp. 1, 3–5: hybrid infrastructure, monitoring and documentation

## Prerequisites
Cloud-Native Service Reliability Lab and basic Terraform/Ansible.

## Technology stack
- Terraform, Azure VNet/VM/Managed Disk, AWS VPC/EC2/EBS/S3
- Ansible, Azure Arc (onboarding supported AWS Linux nodes)
- Kubernetes with Kubespray or a supported equivalent; Helm, HAProxy
- Pacemaker/Corosync or keepalived in a compatible VM lab; DNS/load-balancer-based cloud failover
- Prometheus/Grafana, ELK, incident ticketing API or local mock (ITIL-aligned)

## Proposed architecture
Independent primary Azure and secondary AWS sites run identical synthetic workloads. A private inter-site route or tightly scoped secure connection supports backup/replication; monitoring detects failures and a documented traffic-switch mechanism activates the secondary site. Azure Arc handles supported server inventory/policy rather than magically creating a shared cloud network.

## Implementation checklist
- [ ] Write a business scenario and define RTO, RPO, SLOs, recovery ownership and cost cap.
- [ ] Provision independent subnets, routes, firewall rules and instances with Terraform; add explicit destruction workflow.
- [ ] Use Ansible to install workload/runtime, tune parameters and configure monitoring.
- [ ] Onboard supported AWS hosts into Azure Arc and inspect inventory/policies; review permissions.
- [ ] Deploy a small cluster using Kubespray or equivalent, package workloads with Helm and configure HAProxy/ingress.
- [ ] Test local failover with Pacemaker/Corosync or keepalived in a compatible private lab; use cloud-supported routing/DNS/load balancers for cross-cloud traffic changes.
- [ ] Replicate a synthetic dataset via a tested backup transfer and restore process (e.g. encrypted archive to S3); validate checksums and application readiness.
- [ ] Configure metrics/logs/alerts and a deduplicated incident ticket workflow with severity, owner, timestamps and resolution notes.
- [ ] Inject controlled packet loss, pod/node outage and primary-site failure; create incident, execute recovery and conduct postmortem.
- [ ] Optional: compare Service Fabric concepts with Kubernetes; deploy only if supported and needed.

## Performance, reliability and validation
- [ ] Measure actual time to detect and recover, and actual data loss against a proposed 15-minute RTO and separately defined RPO.
- [ ] Validate secondary service availability and data integrity; demonstrate failback and guard against split-brain.
- [ ] Measure service latency and cloud-to-cloud RTT; report cost and resource usage.
- [ ] Test alerts, ticket creation/deduplication, and reproducible Terraform teardown.
- [ ] Document why any unmet RTO/latency target failed; no claim of 30% improvement without measurements.

## Learning outcomes
- Hybrid clouds, IaC, configuration management, HA/DR, routing/replication and SLOs.
- Incident/change management, observability and failure-testing discipline.

## Deliverables
- [ ] Terraform and Ansible source, deployment charts, network architecture and failover runbook.
- [ ] DR drill report, incident ticket examples, synthetic client tests and cost estimate.

## Scope and constraints
Build the topology with local VMs first and migrate selectively to AWS/Azure when funding allows. No assumption of shared L2, transparent cross-cloud VIPs, or unrestricted VNet/VPC routing.

## Definition of done
Complete the core checklist, commit the implementation and reproducible setup, and publish actual test results (including failures and limitations). Mark optional work explicitly as completed, deferred, or blocked; do not claim unmeasured improvements.
