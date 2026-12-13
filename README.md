# Operation Silent Breach

![Operation Silent Breach portfolio cover](./operation-silent-breach-thumbnail.png)

Operation Silent Breach is a self-directed cybersecurity portfolio project in which I built, configured, and operated a simulated enterprise Security Operations Center using Splunk Enterprise.

I implemented centralized security monitoring, telemetry ingestion, persistent alert management, incident investigation, and detection engineering workflows.

## Results

| Metric | Result |
|---|---:|
| Security events | 16,452 |
| Telemetry sources | 6 |
| EDR alerts investigated | 25 |
| False positives closed | 24 |
| True positives escalated | 1 |
| Potential historical alert reduction | 96% |
| Known true positives retained | 1/1 |
| Synthetic tests passed | 6/6 |

## Technical report

[Read the full case study](Operation_Silent_Breach_Portfolio.pdf).

## Illustrated walkthrough

### 1. Build the monitoring and triage view

I brought six simulated sources into Splunk and built a dashboard to track alert status and disposition. This gave me one place to review and hand off the same cases.

![Splunk SOC monitoring dashboard](./Evidence/SOC_01_Dashboard_overview.png)

### 2. Separate routine behavior from suspicious activity

I compared alerts with known activity and documented why they could be closed. The final register recorded 24 false positives and one true positive out of 25 investigated alerts.

![Final alert dispositions](./Evidence/QA_01_Dispositions.png)

### 3. Correlate evidence before escalating

For the outlier, I connected repeated VPN failures followed by a success with unusual PowerShell activity and network telemetry. The sequence warranted escalation for suspected credential compromise; it did not prove successful exfiltration.

![Authentication events reviewed during the investigation](./Evidence/TP_02A%20-%20Failed%20Logins%20and%20Successful%20Authentication.png)

![Endpoint activity reviewed during the investigation](./Evidence/TP_03%20-%20Suspicious%20PowerShell%20Execution.png)

### 4. Document the handoff

I captured the evidence, timeline, and recommended next actions so a responder could pick up the case without reconstructing the investigation from scratch.

![Incident escalation and documentation](./Evidence/TP_09%20-%20Incident%20Escalation%20and%20Documentation.png)

### 5. Test the tuning against known outcomes

I backtested the tuning against the historical lab alerts and ran six synthetic checks. It would have suppressed 24 of the 25 historical alerts while retaining the one known true positive. That is a lab result, not a production performance claim.

![Historical Splunk backtest](./Evidence/DE_05_Backtest.png)

![Known true positive retained](./Evidence/DE_06_Retained_incident.png)

![Six synthetic edge-case tests](./Evidence/DE_07_Edge_cases.png)

## Repository contents

- `Evidence/`: numbered screenshots of dashboard, incident, QA and detection tests.
- `Telemetry/`: six original simulated CSV datasets.
- `Lookups/soc_alert_management.csv`: reconstructed status/disposition lookup from verified final alert register, not an original export; notes and closure times are not reconstructed.
- `Detection_Backtest.spl`: historical tuning evaluation.
- `Detection_Edge_Cases.spl`: six synthetic validation cases.

## Reproduce the backtest

1. In a Splunk Enterprise lab, create index `soc_lab` and ingest the six CSVs with CSV field extraction and original filenames as source values (adjust query source filters if your installation differs). Parse `timestamp` as UTC event time.
2. Upload `Lookups/soc_alert_management.csv` as a lookup table file in Search & Reporting.
3. Run `Detection_Backtest.spl` with All time selected. Expect 24 false-positive suppression candidates and one retained true positive.
4. Run `Detection_Edge_Cases.spl` to reproduce the six synthetic outcomes.

The original dashboard configuration is not included; screenshots document its observed behavior. No live suppression or containment was performed. The rule is preliminary, evaluated on one known true positive, and requires integrity checks, independent validation and change approval before production use. Successful exfiltration was not confirmed. The telemetry uses simulated identities and reserved example addresses/domains.
