# Migration guide

## 0.3.0: ESPHome 2026.11 compatibility

Release 0.3.0 requires ESPHome 2026.11.0 or newer.

ESPHome 2026.11 requires an explicit device relationship
and removes the previous string-returning hexadecimal
formatting API.

### Upgrade

1. Update ESPHome to 2026.11.0 or newer.
2. Set both the external component and package references
   to `0.3.0`.
3. Compile and install the firmware.
4. Verify telemetry, connection recovery and supported
   controls before restoring unattended automations.

No intentional changes to entity IDs, package variables,
default settings or BLE protocol behavior are introduced.

### Rollback

Restore both repository references to `0.2.1` and use
a compatible ESPHome version (2026.7 through 2026.10)
before recompiling and installing the firmware.

Do not mix external component and package versions.

## 0.2.1: power-flow binary sensor terminology

The binary sensors previously exposed as `Battery Charging` and
`Battery Discharging` were derived only from total input and output power. Those
measurements do not prove battery-current direction, especially during
pass-through or UPS-like operation.

The entities are therefore renamed as follows:

| Previous YAML key / package ID | New YAML key / package ID | Meaning |
|---|---|---|
| `charging` / `${allpowers_id}_charging` | `input_power_active` / `${allpowers_id}_input_power_active` | Total measured input power is greater than zero |
| `discharging` / `${allpowers_id}_discharging` | `output_power_active` / `${allpowers_id}_output_power_active` | Total measured output power is greater than zero |

Update Home Assistant automations, dashboards and history references to the new
entity IDs after installing this release. During pass-through operation both
entities may correctly be on at the same time.

No battery-flow estimate is introduced. Calculating input minus output would not
account for conversion losses, auxiliary consumption or measurement location.
