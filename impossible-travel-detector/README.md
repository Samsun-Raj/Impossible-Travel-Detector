# Impossible Travel Detector

Detecting account takeover with geo-velocity analysis in **Splunk Enterprise**.

**Author:** S Samsun Sundar Raj B.E

## Overview
This project flags logins that are geographically impossible, for example a user signing in from New York and then from Tokyo thirty minutes later. That pattern is a strong indicator of stolen credentials or session hijacking. The project covers the full detection workflow: ingest, enrich, detect, score, alert and visualise.

## Lab Environment
| Component | Details |
|---|---|
| SIEM server | Ubuntu VM running Splunk Enterprise |
| Hypervisor | VMware Workstation Pro (NAT network) |
| Data | 73 **simulated** authentication events, 6 users, 8 cities, 7 days |
| Index | `auth_logs` |
| Fields | `timestamp, user, src_ip, city, country, lat, lon, status` |

> The login data in `data/login_events.csv` is synthetic and was created for this lab. It contains 3 planted account-takeover scenarios and one normal trip used to study false positives.

## How the Detection Works
1. `streamstats` pairs each successful login with the same user's previous login.
2. The haversine formula converts two lat/lon points into distance in km.
3. Speed = distance / elapsed hours.
4. Any hop over 100 km that implies more than 900 km/h (faster than a commercial jet) is flagged.
5. Risk tiers: **CRITICAL** >= 20,000 km/h, **HIGH** >= 5,000 km/h, otherwise **MEDIUM**.

Full query: [`queries/impossible_travel.spl`](queries/impossible_travel.spl)

## Results
| User | Route | Distance | Time gap | Speed | Risk |
|---|---|---|---|---|---|
| arjun | London to Sydney | 16,994 km | 0.33 h | 50,982 km/h | CRITICAL |
| meera | New York to Tokyo | 10,852 km | 0.50 h | 21,704 km/h | CRITICAL |
| samsun | Chennai to London | 8,211 km | 0.75 h | 10,948 km/h | HIGH |
| meera | Tokyo to New York | 10,852 km | 1.07 h | 10,174 km/h | HIGH |
| priya | Chennai to Mumbai | 1,033 km | 0.37 h | 2,817 km/h | MEDIUM |

![Detection results](screenshots/02-detection-results.png)
![Risk scoring](screenshots/03-risk-scoring.png)
![Dashboard](screenshots/04-dashboard.png)

## Alert and Dashboard
- Scheduled alert **Impossible Travel Detected**, running every 15 minutes and triggering when results > 0.
- Dashboard with a world cluster map of login locations and a table of flagged events.
- On live data the alert time range would be the last 15 minutes instead of All time.

## False Positives and Tuning
The Chennai to Mumbai hop (priya) was flagged MEDIUM even though 1,033 km is a normal domestic flight. Planned improvements:
- Raise the minimum distance threshold, or require a time gap shorter than realistic flight time.
- Allow-list corporate VPN and proxy egress IPs, which break geo-location accuracy.
- Keep a lookup of each user's trusted locations and alert only on new countries.
- Combine with failed-login spikes or MFA events before alerting.

## MITRE ATT&CK
- T1078 Valid Accounts
- T1078.004 Cloud Accounts

## Repository Structure
```
impossible-travel-detector/
├── README.md
├── screenshots/   Splunk screenshots (data load, detection, risk scoring, dashboard)
├── data/          simulated login events (CSV)
├── queries/       Splunk SPL detections
└── docs/          final PDF report
```

## Full Report
See [`docs/Impossible_Travel_Detector_Report.pdf`](docs/Impossible_Travel_Detector_Report.pdf).
