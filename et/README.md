# SentinelOps — AI-Powered Industrial Safety Intelligence

Prototype for **ET AI Hackathon 2.0 — Phase 2 Build Sprint**
**Problem Statement 1: AI-Powered Industrial Safety Intelligence for Zero-Harm Operations**

## What it does
SentinelOps fuses six live sensor signals (combustible gas, temperature, vibration, noise, PPE compliance, restricted-zone breaches) into a single weighted **Composite Risk Index (0–100)**, explains *which* factor is driving the risk in real time, and issues a tiered recommended action (Nominal → Elevated → Critical).

## Run it
Just open `src/index.html` in any browser — no build step, no dependencies. It runs a simulated live sensor feed so the full detection → attribution → recommendation loop is visible immediately.

## Files
- `src/index.html` — the working prototype (dashboard + risk engine)
- `docs/SentinelOps_Submission_Document.docx` — detailed submission document
- `build_doc.js` — script used to generate the submission document

## Scoring model
Each sensor is normalized against its own critical threshold and combined via a calibrated weighted sum (see submission document, Section 3, for the full breakdown and rationale).

## Roadmap to production
Replace the simulated feed with real MQTT/OPC-UA ingestion from plant IoT gateways, move scoring into a streaming layer (Kafka), and upgrade the weighted model to a trained anomaly-detection model once historical incident data is available.
