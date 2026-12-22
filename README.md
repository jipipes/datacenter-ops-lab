# datacenter-ops-lab
A hands-on infrastructure lab focused on server architecture, network fundamentals, Linux systems, and systematic troubleshooting.

## Overview
This project explores how IT infrastructure operates from server hardware and storage to operating systems and network communication.

The primary focus is understanding system behavior, identifying failure points, and validating recovery through practical experiments in an isolated lab environment.

## Objectives

- Understand server hardware architecture and component interactions.
- Configure and troubleshoot network connectivity.
- Analyze network protocols and packet flows.
- Investigate system resource and storage issues.
- Develop structured incident response procedures and operational runbooks.

## Lab Environment

| Component | Tool |
|---|---|
| Host OS | Windows 11 |
| Virtualization | Oracle VirtualBox |
| Server OS | Ubuntu Server |
| Network Simulation | Cisco Packet Tracer |
| Packet Analysis | Wireshark |
| Version Control | Git & GitHub |

## Roadmap

- [ ] Phase 1 — Lab environment setup
- [ ] Phase 2 — Server architecture and hardware diagnostics
- [ ] Phase 3 — Storage and RAID
- [ ] Phase 4 — Network topology and configuration
- [ ] Phase 5 — Network protocol and packet analysis
- [ ] Phase 6 — Incident simulation and troubleshooting
- [ ] Phase 7 — Operational runbooks

## Troubleshooting Methodology

Each incident is investigated using the following process:

1. Identify symptoms and scope.
2. Establish potential causes.
3. Collect diagnostic evidence.
4. Isolate the root cause.
5. Apply corrective actions.
6. Verify system recovery.
7. Document findings and preventive measures.

## Status

Work in progress.

All experiments are conducted in isolated personal lab environments. Virtualized and simulated exercises are distinguished from physical server operations.

## Planned Extension: AI Infrastructure

The server, storage, and networking labs provide the foundation for
operating compute clusters. Future exercises will cover:

- CPU job scheduling and node failure recovery with Slurm
- Kubernetes Jobs, resource allocation, and workload failure analysis
- GPU provisioning and workload validation when NVIDIA hardware is available
