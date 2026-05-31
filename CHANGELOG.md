# Changelog

## 1.0.0-prod — 2026-05-31

- Hardened to v1.0-prod per squad doctrine; member of the EnergyTech vertical 6-pack.
- Spec-component repo (no Pages deploy required); AGPL-3.0-or-later, synthetic example data only.
- Pulse universe entry not applicable (no custom subdomain).



## [0.1] — 2026-05-30

### Added

- Initial profile.
- **20-event-type taxonomy** — most extensive Incident Card in the Suite — covering cybersecurity (CIP-008 reportable, BCSI exposure, SCADA spoofing, vendor supply chain), regulatory-clock meta-violations (CIP-008 1-hour missed, TSA 12-hour missed), reliability standards (NERC violation by AI rec, transmission-switching cascading outage), market integrity (FERC + market monitor override), EJ/equity (load shed disparity, restoration disparity, DR enrollment failure, EV charging gap), safety/consumer (critical-medical-equipment household, PSPS overreach, pipeline anomaly), operations (operator veto, OT-IT boundary violation), physical (CIP-014 asset incident).
- 4-tier severity scale (S1-low → S4-critical) reflecting multi-regulator energy landscape.
- **12 regulator referral pathways** — most extensive in the Suite — covering NERC E-ISAC, CISA + TSA, DOE CESER, FERC Office of Enforcement, ISO/RTO Market Monitor (independent), state PUC, EPA Title VI EJ, DOJ Civil Rights, NERC regional entity, AI vendor incident coordination, energy-sector cyber insurer, FBI Cyber Division.
- **7-code `regulatory_reporting_clock_compliance` REQUIRED field** — EnergyTech-unique. Two parallel regulatory clocks (CIP-008 1-hour + TSA 12-hour) each get separate met/missed codes plus a crossover code for pipeline-cyber events that hit both clocks simultaneously.
- **`bes_cyber_system_categorization` + `ot_it_boundary` REQUIRED on every card** — same enums as the audit-stream's `resource.*` fields. Typed cross-repo binding.
- ed25519 signature REQUIRED (not optional, matching the LegalTech Incident Card precedent for high-stakes cards reaching federal agencies).
- Audit-stream emission convention: 6 event kinds (filed / remediated / regulator-referred / regulatory-clock-missed / market-monitor-engaged / ej-referral).
- 16 intended consumers spanning utility C-suite, ISO/RTO operators, NERC regional auditors, NERC E-ISAC staff, TSA + CISA + DOE CESER staff, FERC enforcement, state PUC, EPA EJ, DOJ Civil Rights, outside energy counsel.

### Not yet

- Nuclear plant cybersecurity Incident Card overlay (10 CFR 73.54 NRC regime).
- Microgrid / DERMS Incident Card overlay.
- Cross-border pipeline incident overlay (Canada CER + Mexico CRE).
- Wildfire ignition incident overlay (CA-specific PSPS aftermath).
- Hydroelectric dam cyber-physical incident overlay (FERC dam safety regime).