# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
for published releases.

## [Unreleased]

## [0.3.0] - 2026-11-29

### Changed

- **Breaking change:** Require ESPHome 2026.11.0 or newer.
  Users running ESPHome 2026.7 through 2026.10 should
  remain on release 0.2.1.
- Update the CI ESPHome dependency to 2026.11.1.
- Update linting and testing dependencies.

### Fixed

- Restore compatibility with ESPHome 2026.11 by declaring
  the ALLPOWERS station sub-device with `relation: via`.
- Replace the removed `format_hex_pretty` helper with
  `format_hex_pretty_to` in notification and transport
  debug logs.
- Avoid unnecessary memory allocations and hexadecimal
  formatting when the corresponding BLE logging level
  is disabled at compile time.

## [0.2.1] - 2026-07-24

### Added

- Pinned stable installation instructions and examples to release `0.2.1`,
  added a clearly marked `main` development example,
 and documented release verification, upgrade and rollback procedures.
- Split GitHub issue intake into dedicated bug and compatibility forms;
  the compatibility form now requires GATT UUIDs, a complete sanitized
  BLE notification, simultaneous station/application values and
  explicit control-test results.
- Added a security policy with private reporting guidance, supported-version
  information, response targets and safe testing boundaries, plus a pull
  request template covering test evidence, hardware details, protocol
  provenance, compatibility, documentation and changelog requirements.

### Changed

- Split bug and compatibility issue forms and require the diagnostic
  evidence needed to evaluate a new model safely.


### Fixed

- Renamed the power-flow binary sensors to `Input Power Active` and
  `Output Power Active` so they no longer claim an unverified battery
  charging direction; documented the entity-ID migration and valid
  simultaneous pass-through state.
- Fixed the protocol diagnostic warning log format so both error counters use
  the correct `PRIu32` conversion specifier without compiler warnings.
- Recover the BLE session after a synchronous GATT write queue failure by
  invalidating stale transport handles and scheduling the existing deferred
  reconnect path.
- Added the missing Home Assistant availability wrapper for the Car Charger
  control, gated by the same fresh settings state required by its command.
- Applied the canonical station-name normalization rules to outbound rename
  requests, including whitespace trimming and C0/C1 control rejection.
- Apply canonical station-name validation and normalization to outbound
  Bluetooth rename requests, including placeholder and control-character rejection.

## [0.2.0] - 2026-07-23

### Added

- ECO mode state and control using the R600 settings command, gated by a fresh
  command-`0x03` settings snapshot.
- ECO shutdown-time state and control for the verified 1, 2, 4 and 6 hour values.
- Work mode state and control for Mute, Standard and Fast modes.
- Independent car charger/12 V automotive socket state and control using the
  verified settings bitmap.
- Power-station hardware and firmware version diagnostics from command `0x03`.
- Separate `Settings Available` readiness and confirmed `ECO Mode Status`
  entities for safe Home Assistant controls.
- Experimental, disabled-by-default command-`0x35` Bluetooth name query and
  update with UTF-8, byte-length and response validation.
- Read-only Bluetooth advertised-name diagnostic captured passively without
  requiring or enabling the experimental rename command.
- Bounded pre-connection advertisement window that tries to capture a fresh BLE
  local name without allowing a missing name to block the connection.
- Configurable connection-health keepalive (20 seconds by default) that requests
  a fresh status broadcast immediately after subscribing and periodically.
- Configurable 45-second connection watchdog that recycles an apparently
  connected GATT link after valid protocol traffic stops.
- Experimental, disabled-by-default keepalive (due to beep) that resends the
  last station-reported settings snapshot every 9 minutes by default.
- Persistent Home Assistant controls for enabling keepalive
  and changing its interval from 1 to 9 minutes without reflashing.
- Initial settings keepalive after every newly established BLE session, sent
  as soon as that session provides a real settings snapshot, plus a manual
  Home Assistant button for a one-shot resend.
- Flash-backed station name shared by BLE advertisements and command `0x35`,
  with invalid-name filtering, write deduplication and MAC-bound invalidation.
- Development container for VS Code and GitHub Codespaces with the pinned lint
  and ESPHome dependencies installed automatically.
- Native C++ protocol regression tests for the ALLPOWERS BLE protocol implementation.
  CI execution of the native protocol test binary during validation.
- Pure, hardware-independent GATT discovery decision helpers (`DiscoveryResult`
  and evaluators) used to classify characteristic and notification-subscription
  outcomes deterministically.
- Runtime BLE protocol diagnostics with history counters and last-error details:
  total protocol errors, consecutive protocol errors, last protocol error text,
  and last protocol error uptime (all exposed as optional diagnostic entities).
- Dedicated CI fixture configs: shared `tests/ci-base.yaml` for common build
  setup and `tests/ci-multi.yaml` to validate two concurrent ALLPOWERS package
  instances with distinct IDs and MAC addresses.
- Single-entry validation script (`scripts/validate.sh`) with independent
  `code-quality`, `build`, and per-target `build-target` modes; it runs Python
  syntax checks, Ruff/Flake8/Pylint, C++ format and lint checks, YAML lint,
  native protocol tests, Python protocol tests, and the supported ESPHome
  compile targets.

### Changed

- Split notification handling by protocol command so settings reports cannot be
  misinterpreted as telemetry and valid unsupported commands are ignored safely.
- Regression tests covering notification envelopes, status/settings parsing,
  all AC/DC/light output combinations, ECO read-modify-write preservation,
  every supported ECO shutdown-time value, all verified work modes, and both
  car-charger states.
- Reuse ESPHome's native auto-connect lifecycle after watchdog-initiated
  disconnects instead of maintaining a second reconnect scheduler.
- Rebuild the BLE session after notification-subscription or asynchronous GATT
  write failures instead of leaving an unusable link marked as established.
- Retry the optional command-`0x35` name query up to three times per connection
  and cancel the remaining attempts after a valid response.
- Refactored the ALLPOWERS BLE C++ implementation by splitting
  responsibilities into dedicated protocol, transport, and entity modules.
- Updated the validation workflow to lint and format all split C++
  source/header files and to run the native protocol tests as part of code quality checks.
- Migrated the Python protocol regression tests from a standalone runner script
  to the pytest framework (`python -m pytest tests`) for automatic test discovery
  across the `tests/` directory.
- Extended the native C++ protocol tests with a `make_notification()` frame
  builder, status boundary conditions (zero SOC, max power, max remaining time),
  version-formatter edge cases, frame-validation error paths (short frame,
  invalid header, inconsistent length, bad checksum), wrong-command and
  incomplete-payload parse errors, and the full set of control-frame
  output-combination vectors.
- Added native tests that cover every terminal GATT discovery outcome
  (missing `FFF1`/`FFF2`, unsupported properties, and notification registration
  queue/failure paths) plus successful subscribe readiness.
- Clarified protocol documentation to define the semantic telemetry range for
  state of charge (`0`-`100`) while preserving unknown high-range values for
  other status fields that lack verified limits.
- Extended both native C++ and Python protocol regression tests to accept
  boundary SOC values (`0` and `100`) and reject intact status frames with
  out-of-range SOC values (`101`-`255`).
- Protocol diagnostics are now categorized by source (`transport`, `frame`,
  `status`, `settings`, `device name`) and persisted in runtime memory across
  reconnects so transient parse and transport failures remain actionable.
- The protocol-error latch now resets only when a new GATT session becomes
  ready; historical totals and the last recorded error are retained until
  reboot while consecutive errors are cleared after successful protocol traffic.
- Added native regression tests for protocol diagnostic history, including
  total-error accumulation, consecutive-error reset on success, last-error
  reason/uptime tracking, and session-latch reset behavior.
- Expanded CI compilation coverage to include ESP32 and ESP32-S3 on ESP-IDF,
  ESP32 on Arduino, and a dual-station ESP-IDF configuration, with matrix
  variables for framework and config path.
- Refactored `tests/ci.yaml` to include the shared `ci-base.yaml` package so
  common compile scaffolding is centralized and reused across CI scenarios.
- Refactored GitHub Actions validation into a matrix-driven `validation` job
  that executes `code-quality` and each firmware build target independently via
  the same local script modes used by contributors.
- Preserved the existing CI check names in matrix entries (`Code quality`,
  `Build ESP32 (ESP-IDF)`, `Build ESP32-S3 (ESP-IDF)`,
  `Build ESP32 (Arduino)`, `Build ESP32 dual station (ESP-IDF)`) so
  branch-protection rulesets keep working without renaming required checks.
- Updated contributor and README validation instructions to document full-run,
  per-cycle, and per-target execution (`build-target`) instead of only a single
  all-in-one command.

### Fixed

- Preserve charging mode, AC mode, car/DC port, self-use, reserved bits and the
  current ECO timeout when toggling ECO.
- Preserve the complete settings bitmap when changing ECO shutdown time and
  reject values not exposed by the official R600 application.
- Preserve ECO, car/DC, AC mode, self-use, reserved bits and timeout when
  changing work mode; reject the reserved two-bit value.
- Disable the experimental car charger/12 V automotive socket entity by default
  until reliable control has been confirmed on hardware.
- Recover from unusable GATT sessions by classifying discovery failures,
  resetting transport/control snapshots, and scheduling reconnects for missing
  characteristics, unsupported properties, or notification registration errors.
- Corrected compatibility documentation to require a minimum 16-byte status
  notification frame (header `A5 65`) instead of 15 bytes.
- Reject semantically invalid status packets when the reported state of charge
  is outside `0`-`100`, with a dedicated protocol parse error message.

## [0.1.0] - 2026-07-20

### Added

- External ESPHome component for ALLPOWERS power stations that use the BLE
  protocol implemented by the upstream `madninjaskillz/allpowers-ble` project.
- BLE status parsing for battery level, total input power, total output power,
  estimated remaining time, output states, and protocol diagnostics.
- Control of AC output, DC output, and the integrated light using the verified
  combined output command.
- Experimental AC-frequency reporting for devices that expose the corresponding
  status bit.
- Configurable GATT service UUID, stale-data timeout, scan parameters, initial
  connection behavior, and RSSI update interval.
- Persistent connection control with `Disabled`, `Searching`, and `Connected`
  states.
- Automatic reconnection while the connection control is enabled, and immediate
  disconnection with reconnection disabled when it is turned off.
- Separate Home Assistant subdevice grouping for the power station when the
  ESP32 also hosts unrelated entities.
- Reusable remote ESPHome package and generic examples for dedicated nodes and
  Bluetooth Proxy nodes.
- Optional Home Assistant template switches with dynamic availability.
- Protocol documentation, compatibility matrix, BLE capture instructions,
  migration notes, contribution guidelines, and third-party attribution.
- Regression tests covering status parsing, invalid frames, and all AC/DC/light
  output combinations.
- GitHub Actions validation for Python linting, C++ formatting and linting,
  YAML linting, protocol tests, and ESP32/ESP32-S3 firmware compilation.

### Changed

- Generalized the original R600-specific component and package names to
  `allpowers_ble` so compatibility is expressed by protocol rather than by a
  single product model.
- Improved entity names and diagnostic categories for clearer presentation in
  Home Assistant.
- Replaced protocol magic numbers with named offsets and bit-mask constants.
- Expanded comments and docstrings to explain protocol decisions, connection
  state, safety invariants, GATT setup, and ESPHome code-generation details
  without commenting trivial operations.
- Aligned Python and C++ formatting and lint configuration with ESPHome project
  conventions.
- Made `allpowers_mac` a required package variable instead of using a
  syntactically valid placeholder address.
- Refactored CI into one code-quality job and an ESP32/ESP32-S3 build matrix.
- Improved the optional Home Assistant wrappers with block-level unique IDs,
  predictable default entity IDs, and additional availability checks.

### Fixed

- Declared the Python code-generation enum as a scoped C++ enum so generated
  references use `OutputType::AC`, `OutputType::DC`, and `OutputType::LIGHT`.
- Corrected `uint32_t` log formatting by using the portable `PRIu32` macro.
- Reject short or unrecognized BLE notification frames before reading fixed
  offsets.
- Invalidate telemetry and binary-state entities when BLE disconnects or data
  becomes stale, causing Home Assistant to show unknown values instead of stale
  measurements.
- Block AC, DC, and light commands until the BLE link is established and a fresh
  complete status frame has established the current combined output bitmap.
- Prevent commands requested while disconnected from being deferred and applied
  unexpectedly after reconnection.
- Preserve the last confirmed output bitmap when a GATT write cannot be queued.
- Prevent manual BLE disconnection from being immediately undone by automatic
  reconnection.
- Preserve charging mode, AC mode, car/DC port, self-use, reserved bits and the
  current ECO timeout when toggling ECO.
- Preserve the complete settings bitmap when changing ECO shutdown time and
  reject values not exposed by the official R600 application.
- Preserve ECO, car/DC, AC mode, self-use, reserved bits and timeout when
  changing work mode; reject the reserved two-bit value.

### Security

- Avoid storing installation-specific MAC addresses, IP addresses, credentials,
  or Home Assistant secrets in the public examples.
- Document that the optional ESPHome web server should use digest authentication
  rather than basic authentication.

[Unreleased]: https://github.com/dedalodaelus/esphome-allpowers-ble/compare/0.3.0...devel
[0.3.0]: https://github.com/dedalodaelus/esphome-allpowers-ble/compare/0.2.1...0.3.0
[0.2.1]: https://github.com/dedalodaelus/esphome-allpowers-ble/compare/0.2.0...0.2.1
[0.2.0]: https://github.com/dedalodaelus/esphome-allpowers-ble/compare/0.1.0...0.2.0
[0.1.0]: https://github.com/dedalodaelus/esphome-allpowers-ble/releases/tag/0.1.0