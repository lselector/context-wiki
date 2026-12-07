---
type: company
title: SAP
description: Enterprise software vendor whose SAP Access Control GRC application manages access requests, SoD risk analysis, firefighter access, and access reviews.
tags: [sap, erp, grc, access-control]
---

SAP is a major ERP vendor whose GRC suite (SAP Access Control,
SAP Process Control, SAP Risk Management) implements the access
governance controls tested in [[SOX_Section_404]] audits.

Key facts:
- SAP Access Control 10.1 provides four core capability areas:
  Access Requests (workflow approvals with risk checks), Access
  Risk Analysis (the [[Segregation_of_Duties]] engine), Business
  Role Management, and [[Emergency_Access_Management]]
  ("firefighter" IDs with owners, controllers, reason codes, and
  full session logging).
- Where SoD conflicts cannot be removed, SAP assigns "mitigating
  controls" — its term for [[Compensating_Controls]] — to users,
  roles, or profiles with owners, monitors, and validity periods.
- Periodic [[User_Access_Review]] campaigns, provisioning logs, and
  firefighter [[Audit_Trail]] reports provide re-performable
  evidence for [[ICFR]] testing; it also covers non-SAP systems
  such as [[Oracle]] and JD Edwards.

## Related concepts
[[Segregation_of_Duties]], [[Access_Controls]],
[[Emergency_Access_Management]], [[Compensating_Controls]],
[[User_Access_Review]], [[Audit_Trail]]

## Sources
[[sap_access_control_administration_guide]]
