# Cloud Misconfiguration Audit

## Executive Summary
This project simulates a cloud security misconfiguration assessment performed on a small-to-medium cloud environment.
The objective is to identify high-risk misconfigurations, assess business impact, and propose pragmatic remediation steps
aligned with industry standards.

## Scope
- Identity & Access Management (IAM)
- Network Security
- Storage & Data Protection
- Logging & Monitoring

## Methodology
- Review against CIS Benchmarks
- Manual inspection of cloud configurations
- Risk-based assessment (Likelihood x Impact)
- Mapping findings to business risk

## Key Findings (Draft)
| ID | Area | Risk | Severity |
|----|------|------|----------|
| CM-01 | IAM | Over-permissive roles | High |
| CM-02 | Storage | Public blob access enabled | High |
| CM-03 | Logging | Insufficient audit logging | Medium |

## Deliverables
- Risk register (CSV)
- Executive-ready findings report (PDF)
- Architecture & threat diagrams

## Standards & References
- CIS Benchmarks
- NIST CSF
- ISO 27001 (control mapping)
