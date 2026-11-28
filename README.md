# Operation Silent Breach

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

![SOC dashboard](Evidence/SOC_01_Dashboard_overview.png)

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
