# Cross-framework control crosswalk

One control, mapped to the clauses it satisfies across every framework. This is the core idea behind Trst: collect evidence once, satisfy many frameworks.

| Control | Domain | SOC 2 | SOC 1 | ISO 27001 | DPDP | GDPR | HIPAA | PCI DSS | NIST CSF | ISO 27701 | ISO 42001 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **GV-1** Information security policy set, approved and communicated | Governance | CC1.3<br>CC5.3 |  | A.5.1 |  |  | §164.316 | Req 12 | GV.PO |  |  |
| **GV-2** Information security roles and responsibilities defined | Governance | CC1.3 |  | A.5.2 |  |  | §164.308(a)(2) | Req 12 | GV.RR |  |  |
| **GV-3** Segregation of duties enforced | Governance | CC1.3 | CO-3 | A.5.3 |  |  |  |  |  |  |  |
| **GV-4** Risk assessment program operating | Risk | CC3.1<br>CC3.2 |  |  |  |  | §164.308(a)(1) | Req 12 | ID.RA<br>GV.RM |  |  |
| **GV-5** Legal, regulatory and contractual requirements tracked | Governance | CC2.3 |  | A.5.31 |  |  |  |  | GV.OC |  |  |
| **GV-6** Independent review of information security | Governance | CC4.1<br>CC4.2 |  | A.5.35 |  |  |  |  | ID.IM |  |  |
| **GV-7** Inventory of information and associated assets | Asset Mgmt | CC6.1 |  | A.5.9 |  |  |  | Req 2 | ID.AM |  |  |
| **GV-8** Information classification and labelling | Asset Mgmt | C1.1 |  | A.5.12<br>A.5.13 |  | Art. 5 |  | Req 3 |  |  |  |
| **GV-9** Acceptable use of assets defined | Asset Mgmt | CC1.1 |  | A.5.10 |  |  |  |  |  |  |  |
| **GV-10** Threat intelligence collected and actioned | Risk | CC7.1 |  | A.5.7 |  |  |  |  | ID.RA |  |  |
| **GV-11** Compliance with policies and standards monitored | Governance | CC4.1 |  | A.5.36 |  |  |  |  | GV.OV |  |  |
| **AC-1** MFA enforced on all human accounts | Access Control | CC6.1 | CO-4 | A.8.5 | Sec 8(5) | Art. 32 | §164.312(d) | Req 8 | PR.AA |  |  |
| **AC-2** Access provisioning is authorized | Access Control | CC6.2 | CO-1 | A.5.18<br>A.5.15 |  |  | §164.308(a)(4) | Req 7 | PR.AA |  |  |
| **AC-3** Least-privilege access reviews | Access Control | CC6.3 | CO-3 | A.8.2<br>A.5.18 |  |  |  | Req 7 | PR.AA |  |  |
| **AC-4** Offboarding revokes access within 24h | Access Control | CC6.2 | CO-2 | A.5.18 |  |  | §164.308(a)(3) |  | PR.AA |  |  |
| **AC-5** Identity and authentication information managed | Access Control | CC6.1 |  | A.5.16<br>A.5.17 |  |  |  | Req 8 | PR.AA |  |  |
| **AC-6** Source code access restricted | Access Control | CC6.3 |  | A.8.4 |  |  |  |  |  |  |  |
| **AC-7** Privileged and utility access controlled | Access Control |  | CO-3 | A.8.18<br>A.8.2 |  |  |  | Req 7 |  |  |  |
| **EN-1** Encryption at rest (AES-256) | Encryption | CC6.1 |  | A.8.24 | Sec 8(5) | Art. 32 | §164.312(a) | Req 3 | PR.DS |  |  |
| **EN-2** Encryption in transit (TLS 1.2+) | Encryption | CC6.7 |  | A.8.24 |  | Art. 32 | §164.312(e) | Req 4 | PR.DS |  |  |
| **EN-3** Key management and cryptography policy | Encryption | CC6.1 |  | A.8.24 |  |  |  | Req 3 |  |  |  |
| **DP-1** Data masking for non-production use | Data Protection |  |  | A.8.11 |  | Art. 25 |  | Req 3 |  |  |  |
| **DP-2** Data leakage prevention | Data Protection | C1.1 |  | A.8.12 | Sec 8(5) |  |  |  |  |  |  |
| **DP-3** Secure deletion and retention enforcement | Data Protection | C1.2 |  | A.8.10 | Sec 8(7) | Art. 16-17 | §164.310(d) |  |  |  |  |
| **DP-4** Protection of records | Data Protection | C1.1 |  | A.5.33 |  |  | §164.316 |  |  |  |  |
| **LO-1** Centralized audit logging enabled | Logging & Monitoring | CC7.2 |  | A.8.15 |  |  | §164.312(b) | Req 10 | DE.CM |  |  |
| **LO-2** Continuous monitoring and anomaly detection | Logging & Monitoring | CC7.2 |  | A.8.16 |  |  |  | Req 11 | DE.CM<br>DE.AE |  |  |
| **LO-3** Clock synchronisation | Logging & Monitoring |  |  | A.8.17 |  |  |  | Req 10 |  |  |  |
| **OP-1** Capacity management | Operations | A1.1 |  | A.8.6 |  |  |  |  |  |  |  |
| **OP-2** Secure configuration and hardening baselines | Operations | CC7.1 |  | A.8.9 |  |  |  | Req 2 | PR.PS |  |  |
| **OP-3** Documented operating procedures | Operations |  | CO-7 | A.5.37 |  |  |  |  |  |  |  |
| **VM-1** Vulnerability scanning & SLA-bound patching | Vulnerability Mgmt | CC7.1 |  | A.8.8 |  |  |  | Req 6<br>Req 11 | ID.RA<br>PR.PS |  |  |
| **VM-2** Malware protection | Vulnerability Mgmt | CC6.8 |  | A.8.7 |  |  | §164.308(a)(5) | Req 5 | PR.PS |  |  |
| **CM-1** Code changes peer-reviewed & approved | Change Mgmt | CC8.1 | CO-6 | A.8.32 |  |  |  | Req 6 | PR.PS |  |  |
| **CM-2** Secure development lifecycle & coding | Change Mgmt | CC8.1 | CO-5 | A.8.25<br>A.8.28 |  |  |  | Req 6 |  |  |  |
| **CM-3** Separation of dev, test and production | Change Mgmt |  | CO-5 | A.8.31 |  |  |  | Req 6 |  |  |  |
| **CM-4** Security testing in development | Change Mgmt |  |  | A.8.29 |  |  |  | Req 11<br>Req 6 |  |  |  |
| **NW-1** Network security controls / firewalls | Network | CC6.6 |  | A.8.20<br>A.8.21 |  |  |  | Req 1 | PR.IR |  |  |
| **NW-2** Network segregation | Network |  |  | A.8.22 |  |  |  | Req 1 | PR.IR |  |  |
| **NW-3** Web filtering | Network |  |  | A.8.23 |  |  |  | Req 1 |  |  |  |
| **HR-1** Background screening on new hires | People Security | CC1.4 |  | A.6.1 |  |  |  | Req 12 |  |  |  |
| **HR-2** Security awareness training completed | People Security | CC1.4 |  | A.6.3 |  |  | §164.308(a)(5) | Req 12 | PR.AT |  |  |
| **HR-3** Employment terms and NDAs in place | People Security | CC1.4 |  | A.6.2<br>A.6.6 |  |  |  |  |  |  |  |
| **HR-4** Disciplinary process & termination duties | People Security | CC1.5 |  | A.6.4<br>A.6.5 |  |  |  |  |  |  |  |
| **HR-5** Remote working policy and controls | People Security | CC6.1 |  | A.6.7 |  |  |  |  |  |  |  |
| **HR-6** Security event reporting channel | People Security | CC7.3 |  | A.6.8 |  |  |  |  | DE.AE |  |  |
| **PH-1** Physical security perimeter and entry controls | Physical | CC6.4 | CO-10 | A.7.1<br>A.7.2 |  |  | §164.310(a) | Req 9 | PR.IR |  |  |
| **PH-2** Equipment and media security / disposal | Physical |  |  | A.7.10<br>A.7.14 |  |  | §164.310(d) | Req 9 |  |  |  |
| **PH-3** Clear desk and secure areas | Physical | CC6.4 |  | A.7.7<br>A.7.6 |  |  |  |  |  |  |  |
| **VE-1** Supplier risk reviews & agreements | Vendor Mgmt | CC9.2 |  | A.5.19<br>A.5.20 | Sec 8(2) | Art. 28 | §164.308(b) |  | GV.SC |  |  |
| **VE-2** Cloud & ICT supply-chain security | Vendor Mgmt | CC9.2 |  | A.5.23<br>A.5.21 |  |  |  |  | GV.SC |  |  |
| **IR-1** Incident response plan & preparation | Incident Mgmt | CC7.4 |  | A.5.24<br>A.5.26 |  |  | §164.308(a)(6) | Req 12 | RS.MA |  |  |
| **IR-2** Security events assessed and triaged | Incident Mgmt | CC7.3 |  | A.5.25 |  |  |  |  | DE.AE<br>RS.AN |  |  |
| **IR-3** Breach notification process | Incident Mgmt |  |  | A.5.26 | Sec 8(6) | Art. 33<br>Art. 34 | §164.308(a)(6) |  | RS.CO |  |  |
| **BC-1** Automated backups with tested restore | Resilience | A1.2 | CO-8 | A.8.13 |  |  | §164.308(a)(7) |  | RC.RP |  |  |
| **BC-2** Business continuity & ICT readiness | Resilience | A1.3 |  | A.5.29<br>A.5.30<br>A.8.14 |  |  |  |  | RC.RP |  |  |
| **PR-1** Privacy notice provided at collection | Data Privacy | P1.1 |  | A.5.34 | Sec 5 | Art. 12-14 |  |  |  | 7.3 |  |
| **PR-2** Consent capture & withdrawal | Data Privacy | P2.1 |  |  | Sec 6 | Art. 7 |  |  |  | 7.2 |  |
| **PR-3** Data-principal rights (access/erasure) | Data Privacy | P5.1 |  |  | Sec 11<br>Sec 12 | Art. 15<br>Art. 16-17 |  |  |  | 7.3 |  |
| **PR-4** Grievance & complaint handling | Data Privacy | P8.1 |  |  | Sec 13 |  |  |  |  | 7.3 |  |
| **PR-5** Privacy by design and default | Data Privacy |  |  | A.5.34 | Sec 8(4) | Art. 25 |  |  |  | 7.4 |  |
| **PR-6** Records of processing maintained | Data Privacy |  |  |  |  | Art. 30 |  |  |  | 7.2 |  |
| **AI-1** AI governance policy and roles | AI Governance |  |  |  |  |  |  |  |  |  | A.2<br>A.3 |
| **AI-2** AI system impact assessment | AI Governance |  |  |  |  |  |  |  |  |  | A.5 |
| **AI-3** AI data quality and lifecycle management | AI Governance |  |  |  |  |  |  |  |  |  | A.6<br>A.7 |
