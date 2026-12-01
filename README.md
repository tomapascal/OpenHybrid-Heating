# OpenHybrid Heating

Open-source, local-first hybrid heating management for Home Assistant.

**Status: early-stage development and real-world experimentation.** This repository includes a sanitized real-world ESPHome configuration and register inventory; it is not yet a production-ready integration.

## Purpose

Residential heating equipment from different manufacturers often lacks a common control interface. OpenHybrid Heating aims to coordinate a heat pump, a hydro pellet stove and multiple heating zones while improving energy monitoring, reliability and interoperability.

## Reference installation

- De Dietrich Alezio S 16 kW heat pump with GTW-08 Modbus gateway
- Palazzetti Jackie Idro hydro pellet stove
- Hydraulic buffer and three heating zones with circulation pumps
- Netatmo thermostats
- Home Assistant Green, ESPHome and ESP32
- Temperature sensing and local automation

## Objectives

- Read and validate heat pump telemetry through Modbus.
- Investigate instantaneous COP using measured thermal output and electrical input.
- Coordinate heat sources according to outdoor temperature, demand and equipment availability.
- Preserve manufacturer safety controls and provide safe fallback behavior.
- Build reusable configurations, dashboards and documentation for the Home Assistant community.

## Documentation

- [Architecture](docs/architecture.md)
- [Modbus and COP research](docs/modbus-cop.md)
- [Roadmap](ROADMAP.md)
- [ESPHome reference firmware](esphome/README.md)
- [GTW-08 register inventory (94 distinct addresses)](docs/gtw08-registers.md)
- [Configuration examples](examples/README.md)
- [Security](SECURITY.md)

## Community

Feedback, reproducible measurements and interoperability contributions are welcome. No adoption or performance figures have been established yet.

Do not deploy experimental control logic without validating it against manufacturer requirements and the actual hydraulic and electrical installation. Never bypass equipment safety protections.

License selection is pending; no license grant is implied until a license is published.
