# BoreholeBrain
> Groundwater well permit tracking and aquifer overallocation alerting for municipal water districts

BoreholeBrain is an early-stage prototype aimed at replacing the spreadsheet-driven workflows that most county water departments still rely on. The concept: a single dashboard that consolidates well permits, drilling logs, and aquifer stress data, then flags potential overallocation before it becomes a crisis. It's built for the water managers and municipal engineers who are currently doing this work by hand.

## Features
- Unified view of well permits, drilling logs, and aquifer stress tests across water districts
- Cross-references active drilling applications against current water table data to surface overallocation risk
- Ingests USGS groundwater data to inform permit review
- Dashboard interface designed for water district staff, not data scientists

## Integrations
- USGS National Water Information System (water table data — scaffolded, not fully wired)

## Architecture
This is a prototype codebase at concept stage. The current structure reflects a single-application layout with a dashboard front end and basic data ingestion logic for USGS feeds. No persistent database or production infrastructure is in place yet.

## Status
> 🧪 Early prototype / concept. Not production-ready.

## License
MIT