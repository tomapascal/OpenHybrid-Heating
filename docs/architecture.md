# Architecture

## Conceptual layout

```mermaid
flowchart TD
  HA[Home Assistant] --> ESP[ESPHome / ESP32]
  ESP --> GTW[GTW-08 Modbus gateway]
  GTW --> HP[Heat pump]
  HA --> ST[Pellet stove integration]
  HA --> Z[Three heating zones]
  HP --> B[Hydraulic buffer]
  ST --> B
  B --> Z
  S[Temperature and demand sensors] --> HA
```

This is a conceptual diagram, not a wiring or hydraulic installation plan.

## Control strategy under development

Prefer the heat pump in mild weather (initial threshold: 10°C); evaluate pellet heating in colder conditions. Use hysteresis, minimum run/off times and validated demand signals. Heat pump fallback should be available when the stove is unavailable, subject to equipment limits.

Separate monitoring from actuation. Treat missing or stale telemetry as unknown, not as zero. Preserve independent equipment protections, circulation requirements, defrost and frost protection. Validate transitions and failure modes before enabling automatic control.
