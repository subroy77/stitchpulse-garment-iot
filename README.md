# StitchPulse IoT

Garment factory production and machine-intelligence prototype.

## Run locally

Open `index.html` in a modern browser. No build step or third-party JavaScript dependency is required.

## Prototype features

- 12 simulated sewing-machine records across three production lines
- Output, efficiency and utilization indicators
- Hourly production trend chart
- Machine state cards and simulated downtime/maintenance alerts
- Line filter, shift selector, pause/resume and CSV export

## Important limitation

This is a front-end demonstration using synthetic telemetry. It is not connected to physical machines, sensors, PLCs, ERP or MES. The displayed values and events are illustrative, not measured production results.

## Intended next engineering phase

1. Factory discovery: machine makes/models, signal availability, line layout, shift/operation definitions and production targets.
2. Sensor feasibility: non-invasive run-state sensing, stitch/pulse counting where appropriate, and optional energy measurement.
3. Edge acquisition: industrial gateway or MCU, local buffering, device identity and health monitoring.
4. Data pipeline: MQTT over TLS, authenticated ingestion, time-series persistence and device provisioning.
5. Production semantics: style/order/operation/operator context and validated output-counting rules.
6. Pilot: instrument a small representative set of machines; compare sensor-derived counts and downtime with supervisor records before scaling.

## Suggested architecture

Machine signals/sensors → edge node/gateway → MQTT/TLS → ingestion API → time-series/database layer → dashboard, alerts and reports.

Do not assume every sewing machine exposes a standard digital output or stitch counter. Select sensing only after inspecting the actual machines and validating counting accuracy on the factory floor.
