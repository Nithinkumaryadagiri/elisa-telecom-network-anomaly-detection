# Telecom Network Anomaly Detection and Alerting

Synthetic learning project built Dec 2026 for internship preparation. Architecture: ingest -> validate -> analyse -> report -> monitor.

- Modelled cell traffic patterns by hour and region to flag unusual drops, spikes and congestion before customer impact grows.
- Compared alerts with maintenance windows and known events to reduce false alarms and prioritise genuine incidents.
- Reported precision, recall and alert delay by region, with drift checks when traffic behaviour changes seasonally.

Run: `python3 main.py`  Tests: `python3 -m pytest -q` or unittest.
