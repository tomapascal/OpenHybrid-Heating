# Modbus and COP research

The GTW-08 gateway is the planned source of heat pump telemetry. Register addresses, scaling, units, signedness and firmware compatibility must be verified against manufacturer documentation and read-only tests. No unverified register map is published here.

## Measurement goals

Outdoor temperature, supply and return temperatures, water flow, operating state, electrical input and thermal output are candidate measurements, subject to availability.

Instantaneous heating COP = thermal output (kW) / electrical input (kW).

For water, approximate thermal output = 1.163 × flow (m³/h) × temperature difference (K). Adjust for fluid properties if glycol is present. Use synchronized measurements, account for meter boundaries and mark unavailable or invalid data as unknown. Do not treat defrost or standby as ordinary heating operation.

Start with read-only register access; document observed values, firmware versions and validation methods. Do not write registers during discovery.
