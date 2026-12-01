# ESPHome reference firmware

Sanitized snapshot of the reference installation configuration, retrieved 2026-12-01. It includes experimental diagnostics, write-capable controls and autonomous fallback logic. It has not been compiled or independently validated for this publication. Do not flash as-is. The AP016 authorization alone was observed not to stop heating in the reference installation; zone mode control was added on November 27. This is installation-specific, not a universal recommendation.

Hardware: Waveshare ESP32-S3-POE-ETH-8DI-8RO, W5500 Ethernet, RS485, GTW-08 slave 100, 9600 baud, 8N1. Verify pinout, bus direction control and electrical compatibility. Create local secrets.yaml with pac_api_key and pac_ota_password. Start with monitoring only; remove write-capable number/switch entities and automatic write logic before bench testing. Preserve all manufacturer safety functions.

See [register inventory](../docs/gtw08-registers.md). Native COP registers 462 and 9230 are diagnostic candidates, not confirmed valid readings. Thermal output is calculated from flow and temperature difference; electrical input is measured separately in Home Assistant.
