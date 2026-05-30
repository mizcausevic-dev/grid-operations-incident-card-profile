# grid-operations-incident-card-profile

> **EnergyTech Incident Card — Spec #5 of the EnergyTech 6-pack.** Profile of the [AI Incident Card spec](https://github.com/mizcausevic-dev/incident-card-spec) scoped to AI-implicated grid-operations incidents at utilities, ISO/RTOs, balancing authorities, transmission operators, pipeline operators, and AI vendors. Covers cybersecurity (CIP-008 reportable), regulatory-clock violations (1-hour CIP-008 + 12-hour TSA), NERC reliability standard violations, FERC market integrity events, EJ-pattern bias incidents, critical-medical-equipment household response failures, PSPS overreach, OT-IT boundary violations, vendor supply chain incidents, cascading outages, BCSI exposure.

Part of the [Kinetic Gain Protocol Suite](https://suite.kineticgain.com).

> Status: v0.1 draft. Profile at [`profile.json`](./profile.json).

## What this profile is

A **structured incident-record format** signed by the attesting utility / ISO-RTO officer, sufficient for NERC E-ISAC, TSA + CISA, DOE CESER, FERC Office of Enforcement, ISO/RTO Market Monitor, state PUCs, EPA Office of Environmental Justice, DOJ Civil Rights, and (where required) the FBI Cyber Division to triage and respond.

**20 event types** — the most extensive Incident Card taxonomy in the Suite, reflecting the breadth of regulator + harm-class surface in the energy sector:

| Class | Sample event types |
| --- | --- |
| Cybersecurity | `cip-008-reportable-cyber-incident`, `bcsi-exposure-via-ai-vendor-tool`, `scada-spoofing-attempt-detected`, `ai-vendor-supply-chain-incident-cip-013-trigger` |
| **Regulatory clock meta-violations** | `cip-008-1-hour-notification-window-missed`, `tsa-sd-2021-02c-12-hour-window-missed` |
| Reliability standard | `nerc-reliability-standard-violation-by-ai-recommendation`, `transmission-switching-cascading-outage` |
| Market integrity | `ferc-market-integrity-event-flagged`, `ai-recommended-wholesale-market-action-overridden` |
| EJ / equity | `ai-driven-load-shed-allocation-disparity`, `ai-driven-outage-restoration-priority-disparity`, `demand-response-program-enrollment-systematic-failure`, `ev-charging-deployment-systematic-gap-in-dac-tracts` |
| Safety / consumer | `critical-medical-equipment-household-response-failure`, `psps-overreach-ai-recommendation`, `pipeline-pressure-anomaly-with-downstream-impact` |
| Operations | `ai-recommended-action-vetoed-by-human-operator`, `ot-it-boundary-violation` |
| Physical | `physical-security-incident-at-cip-014-asset` |

## EnergyTech-distinctive design

**Regulatory clock meta-violations as first-class event types.** Two event types — `cip-008-1-hour-notification-window-missed` and `tsa-sd-2021-02c-12-hour-window-missed` — exist specifically because **missing the reporting window IS its own violation, separately enforceable from the underlying incident**. A utility that has a CIP-008 reportable incident AND misses the 1-hour window has two NERC violations stacked, not one. No other vertical's Incident Card has meta-violations of this kind because no other vertical has wall-clock regulatory deadlines as deep in its enforcement model.

**`regulatory_reporting_clock_compliance` REQUIRED field with 7-code taxonomy.** Every Incident Card must declare which clocks applied and whether they were met:
- `no-regulatory-clock-applicable`
- `cip-008-1-hour-window-met` / `cip-008-1-hour-window-MISSED`
- `tsa-12-hour-window-met` / `tsa-12-hour-window-MISSED`
- `both-clocks-applicable-both-met` / `both-clocks-applicable-one-or-both-MISSED`

A pipeline-cyber crossover event triggers both clocks (CIP-008 + TSA), to different regulators on different deadlines.

**`bes_cyber_system_categorization` + `ot_it_boundary` REQUIRED on every card.** Same fields the audit-stream carries on every event — typed cross-repo binding. The incident's CIP-002 tier and OT/IT side drive every downstream referral.

**12 regulator referral pathways including ISO/RTO Market Monitor + EPA Title VI EJ + DOJ Civil Rights + FBI Cyber Division.** The energy sector touches more regulators than any other vertical: NERC E-ISAC, TSA + CISA, DOE CESER, FERC Office of Enforcement, ISO/RTO Market Monitor (independent), state PUCs, EPA, DOJ, NERC regional entity, AI vendor, insurer, FBI. The Incident Card has to know which combination fires.

**ed25519 signature REQUIRED.** Incident Cards reach federal agencies + potentially FBI. There has to be an attesting officer whose name is on the line.

## Use

```bash
# Validate the profile is well-formed
node -e "JSON.parse(require('fs').readFileSync('profile.json','utf8'))"
```

## What this is NOT

- Not a NERC compliance finding — NERC's separate Violations process determines penalties.
- Not FERC enforcement action — supports the referral pathway.
- Not a TSA / CISA pipeline directive citation — supports the reporting obligation.
- Not a substitute for utility's NERC CIP Self-Reports + Mitigation Plans.

## Composes with

- [`incident-card-spec`](https://github.com/mizcausevic-dev/incident-card-spec) — upstream spec
- [`grid-decision-record-audit-stream`](https://github.com/mizcausevic-dev/grid-decision-record-audit-stream) — emits `energytech_ai_incident.filed` / `.remediated` / `.regulator_referred` / `.regulatory_clock_missed` / `.market_monitor_engaged` / `.ej_referral` events
- [`nerc-cip-readiness-evidence-bundle`](https://github.com/mizcausevic-dev/nerc-cip-readiness-evidence-bundle) — compliance bundle
- [`grid-operator-bias-coverage-lab`](https://github.com/mizcausevic-dev/grid-operator-bias-coverage-lab) — bias bundle (EJ pattern incidents reference findings here)
- [`state-puc-ai-disclosure-tracker`](https://github.com/mizcausevic-dev/state-puc-ai-disclosure-tracker) — state PUC lifecycle tracker
- [Kinetic Gain Protocol Suite](https://suite.kineticgain.com) — umbrella

## Compliance posture

**Incident-readiness scaffolding** for utility + grid operator + pipeline operator AI tools. Card format does not establish NERC CIP compliance, does not waive any defenses, does not constitute findings. Per the standing public-language guardrail across the Suite.

## License

Profile + supporting documentation: MIT.
