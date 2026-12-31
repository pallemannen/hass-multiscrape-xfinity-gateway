# Changelog

All notable changes to this project are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [1.7.6] - 2026-12-31

### Changed

- The error for a missing multiscrape points to the Marketplace, which replaces HACS from Home Assistant 2026.11.
- README: Installation with the Marketplace.

## [1.7.5] - 2026-11-27

### Fixed

- Brand images meet Home Assistant's sizes: `brand/icon.png` is 256×256 (was 128×128), `brand/logo.png` 256×256 (was 512×512), with the 512×512 originals as `icon@2x.png` and `logo@2x.png`.

## [1.7.4] - 2026-10-30

### Fixed

- Works with multiscrape 9.2.0. Its entity base class now requires a `_restore_value` method and a `_sensor_selector` on every entity, so without this release most Xfinity entities fail to load after updating multiscrape. multiscrape 9.1 keeps working.

### Changed

- With multiscrape 9.2.0, sensors that read a single field, and the Wi-Fi switches and Wi-Fi Mode, have their CSS selection done off the event loop.

## [1.7.3] - 2026-10-19

### Fixed

- Without multiscrape installed, setup now shows the "multiscrape is not installed" message instead of a generic error. Nothing that needs multiscrape (including beautifulsoup4, which comes with it) is imported until the installation check has passed.

### Changed

- The HACS validation no longer ignores the brands check; the in-tree `brand/` icons satisfy it.

## [1.7.2] - 2026-10-06

### Fixed

- DRAM/Flash memory sensors now use MiB as native unit. The gateway reports binary megabytes, so MB was wrong by ~5%. Home Assistant may ask once how to handle the long-term statistics unit change.

## [1.7.1] - 2026-10-02

### Changed

- "Internet Connectivity Test" is now "Connectivity Test", matching Connectivity Test Packet Loss. Its entity ID moves to `binary_sensor.xfinity_gateway_connectivity_test` unless renamed by hand; history is kept.
- Wi-Fi switches and Wi-Fi Mode are unavailable in bridge mode, where the gateway's Wi-Fi is off whatever the settings say.

### Fixed

- Switches, Wi-Fi Mode and binary sensors were unknown for up to a scan interval after startup or reload; all entities now take their state from the first fetch right away.

## [1.7.0] - 2026-10-02

### Added

- Binary sensors WAN, LAN 1-4, and Wi-Fi 2.4/5/6 GHz.
- An "IP Address" sensor: the address Home Assistant reaches the gateway on (the configured host, resolved).
- Icons for every entity in `icons.json`, so disabled entities show icons too.
- Wi-Fi 2.4/5/6 GHz switches and a Wi-Fi Mode select (which radios are on).
- Wi-Fi 2.4/5/6 GHz SSID sensors.
- Unerrored, Correctable and Uncorrectable Codewords sensors, summed over the downstream channels.
- Test Connectivity button, with Internet Connectivity Test and Connectivity Test Packet Loss for the result.
- Restart Wi-Fi Module and Restart buttons, disabled by default.

### Changed

- Connectivity now means WAN up and (any LAN port connected or any Wi-Fi band active); WAN alone is the new WAN sensor.
- Names aligned with the AT&T Gateway integration: "WiFi" → "Wi-Fi", "LAN Connection" → "LAN", "IP Address"/"Netmask" → "LAN IP Address"/"LAN Netmask", "Hardware Revision" → "Hardware Version".
- Entity IDs follow the entity name. Old automatic IDs are renamed at startup; IDs renamed by hand are left alone. Product Type moves to `sensor.xfinity_gateway_product_type` and Model to `sensor.xfinity_gateway_model`.
- LAN Speed and LAN 1-4 Speed are numbers in Mbit/s (unknown when a port is down).
- Binary sensors map only known gateway values to on/off; anything unexpected is unknown instead of off.
- Icons match the AT&T Gateway integration (on/off variants for DHCP, Bridge Mode, LAN ports and Wi-Fi; netmask `mdi:slash-forward-box`).

### Removed

- Sensors that duplicated a binary sensor or another sensor: Connection Status (→ WAN), DHCP Client (IPv4/IPv6) and DHCP Server Status (→ the DHCP binary sensors), LAN 1-4 Connection Status and Wi-Fi 2.4/5/6 GHz Status (→ binary sensors), Mode and Bridge Message (→ Bridge Mode), LAN MAC Address (→ MAC Address). Their registry entries are removed at startup.

## [1.6.0] - 2026-08-24

### Added

- New sensors scraped from the gateway's Hardware page (`/hardware.jst`):
  Hardware Revision, Processor Speed, and DRAM/Flash Total/Used/Available
  Memory. Model, Vendor and Serial Number on that page are not duplicated -
  they're already exposed via the existing network_setup.jst-sourced sensors.

## [1.5.0] - 2026-08-19

### Added

- All entities now group under a single device (manufacturer/model/serial/software
  version read from the gateway itself), instead of appearing as ungrouped entities.
- Config flow now asks for a device name (defaults to "Xfinity Gateway" - change
  it if you want something else), used both as the config entry title and the
  device name shown in the UI.

### Fixed

- `sensor.xfinity_gateway_mac_address` always reported `unavailable`. Its Wi-Fi MAC
  lookups were missing the `context` needed to read the Wi-Fi page's already-fetched
  content, causing every scrape attempt to fail.
- `sensor.xfinity_gateway_mode` always reported `unknown`. Its `SensorDeviceClass.ENUM`
  device class was being silently discarded during setup - the same root cause
  already fixed for the connectivity binary sensors in 1.3.2, but missed here since
  this sensor was added in the same release (1.4.0) that introduced that fix.

## [1.4.0] - 2026-08-18

### Added

- `sensor.xfinity_gateway_mode`, reporting `Bridge` or `Router`, reusing the
  same Bridge Message detection text (`"in bridge mode"`) already used by
  `binary_sensor.xfinity_gateway_bridge_mode`. Icon switches between
  `mdi:bridge` and `mdi:router` depending on state. (#10)

### Fixed

- `binary_sensor.xfinity_gateway_connectivity` and
  `binary_sensor.xfinity_gateway_lan_connection` never actually reported
  `device_class: connectivity`. Both classes set `_attr_device_class` as a
  class attribute, but `MultiscrapeEntity.__init__` unconditionally does
  `self._attr_device_class = device_class` from its own constructor
  parameter - which both classes called with `None`. That instance
  assignment ran after the class body, silently overwriting the class
  attribute back to `None` on every setup, so the entities always reported
  `device_class: null` regardless of source, on every version since v1.3.1.
  Fixed by passing the device class through the constructor instead. (#11)

## [1.3.2] - 2026-08-15

### Fixed

- Bridge Message icon never rendering - `mdi:bridge-mode` isn't a real
  Material Design Icon, `mdi:bridge` is.

## [1.3.1] - 2026-08-15

### Fixed

- Client-count sensors (LAN, Wi-Fi 2.4/5/6 GHz, derived WiFi total) crashing
  with `'int' object has no attribute 'strip'` - the shared value_template's
  `parse_result=True` silently converts a bare number like `"0"` into a
  native int before it reaches our code.

### Changed

- Renamed "IP Address"/"IPv6 Address" to "External IP Address"/"External
  IPv6 Address" to avoid colliding with the new LAN IP Address sensor.
- Renamed "Vendor" to "Manufacturer" to match its entity_id.
- Wi-Fi 2.4/5/6 GHz Status sensors now show a dynamic wifi/wifi-off icon
  based on Active state.

## [1.3.0] - 2026-08-15

### Added

- Large feature addition - scrapes four gateway pages now instead of one,
  sharing a single authenticated session:
  - `network_setup.jst`: DHCP Client (IPv4/IPv6), Vendor, Model, Product
    Type, Software Version, Bridge Message
  - `connection_status.jst` (new): LAN IP/Netmask/DHCP Server
    Status/Client Count, per-band (2.4/5/6 GHz) Wi-Fi status and client
    counts, derived Number of WiFi Clients
  - `lan.jst` (new): per-port (1-4) LAN connection status and speed, LAN
    MAC Address, derived LAN Connection and LAN Speed
  - `wifi.jst` (new): per-band Wi-Fi MAC addresses, derived overall MAC
    Address (LAN > 2.4GHz > 5GHz > 6GHz priority)
  - New binary sensors: DHCP Client, DHCPv6 Client, DHCP Server, Bridge
    Mode (custom Enabled/Disabled wording), WiFi, LAN Connection

## [1.1.2] - 2026-08-15

### Changed

- Reverted the temporary debug logging from v1.1.1 - the underlying
  scraping failure was just a wrong stored password, now fixed via
  Reconfigure. No functional change beyond turning `log_response` back off.

## [1.1.0] - 2026-08-14

### Added

- Icons for all 14 entities, shipped with the integration (Connection
  Status and Connectivity change based on state).
- Reconfigure option (Settings -> Devices & Services -> Xfinity Gateway ->
  Reconfigure) to change host/username/password/scan interval without
  deleting and re-adding the integration.

### Fixed

- Config flow now correctly detects a failed login on gateways that return
  HTTP 200 for every page regardless of auth state, by checking for the
  login page's own header instead of relying on HTTP error codes.

## [1.0.2] - 2026-08-14

### Fixed

- Config entry setup crashing with `RuntimeError: This should only be used
  outside of config entries.` - the coordinator's shutdown was being
  registered manually (correct for multiscrape's own YAML-only use, wrong
  for our config-entry-based setup, where HA core already handles it
  automatically).

## [1.0.1] - 2026-08-14

### Added

- First release of the Xfinity Gateway custom integration.
- Real HA integration depending on multiscrape, reusing its HTTP session /
  form-auth / scraper / coordinator internals directly instead of
  reimplementing them.
- Config flow (host/username/password/scan interval), credentials
  validated live against the gateway during setup.
- Native Connectivity and Last Reboot sensors, replacing manual Template
  Helpers. Last Reboot is anchored on the gateway's own reported clock, not
  Home Assistant's.
- Swedish (sv) translation.

### Fixed

- Config flow failing with "Failed dependencies multiscrape" when
  multiscrape has no `multiscrape:` YAML config of its own - the
  integration only needs multiscrape installed, not loaded.
