# Enterprise Cybersecurity Risk Assessment

**Lauren Atkens | WGU individual academic project | October 2026**

An asset-based cybersecurity risk assessment of a fictional municipal utility using the NIST Risk Management Framework (RMF). This repository is a public, AI-assisted portfolio adaptation of the existing academic case study, not the original submission or employer work.

[Full case study](https://laurenly1.github.io/atkportfolio/work/enterprise-risk/) · [Assessment brief (PDF)](https://laurenly1.github.io/atkportfolio/enterprise-risk.pdf) · [Original recreated risk matrix (CSV)](https://laurenly1.github.io/atkportfolio/wgu-risk-matrix.csv)

## Scope and method

- Identify assets, vulnerabilities and plausible threat scenarios affecting a fictional IT/OT environment.
- Record qualitative likelihood and impact for each risk. Preserve the ratings from the academic assessment rather than inventing numerical scores.
- Recommend safeguards using least privilege, access control, segmentation, encryption and monitoring.
- Communicate business implications and a proposed validation approach for risk owners.

## Risk matrix

| Asset | Risk | Likelihood | Impact | Proposed controls |
| --- | --- | --- | --- | --- |
| VPN gateway | Unauthorized remote access | High | High | MFA, least privilege, periodic access reviews |
| SCADA | Water-treatment disruption | High | Very High | IT/OT segmentation and controlled access |
| Billing database | Customer data theft | Very High | High | Encryption, RBAC and database logging |

## Proposed control validation (planning only)

| Control | Evidence to request | Suggested validation |
| --- | --- | --- |
| Remote access | MFA settings, approved vendor accounts, access review records | Confirm sampled remote accounts require MFA and approved access |
| IT/OT isolation | Network diagram, approved firewall rules, change records | Review allowed communication paths and verify only approved traffic in a controlled environment |
| Billing data protection | Encryption configuration, role matrix, log samples | Verify encryption settings, authorization and logging against documented requirements |

## Work products

- [Risk register excerpt](risk-register.csv) — structured version of the three published risk entries.
- [Portfolio assessment brief](https://laurenly1.github.io/atkportfolio/enterprise-risk.pdf) — summary of findings and recommendations.
- [Full published risk matrix](https://laurenly1.github.io/atkportfolio/wgu-risk-matrix.csv) — canonical downloadable evidence.

## Framework references

- [NIST SP 800-37 Rev. 2 — Risk Management Framework](https://csrc.nist.gov/pubs/sp/800/37/r2/final)
- [NIST SP 800-53 Rev. 5 — Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5)
- [NIST SP 800-82 Rev. 3 — Guide to Operational Technology Security](https://doi.org/10.6028/NIST.SP.800-82r3)

## Limitations

The organization is a fictional academic scenario. Ratings are qualitative; residual risk, control effectiveness, implementation and remediation closure are not asserted. The proposed validation procedures are illustrative additions, not completed tests. The original WGU submission and private student information are not published.
