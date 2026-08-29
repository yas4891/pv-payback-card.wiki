# Combining production from multiple inverters

This guide creates one sensor for the combined PV production of multiple inverters.

PV Payback Card accepts one entity for each input value. A Template helper combines several production sensors into one cumulative energy sensor.

Use a site-wide, vendor-neutral name for this combined sensor. A name such as `PV Production Site Total` and an entity ID such as `sensor.pv_production_site_total` remain correct after an inverter change.

```mermaid
flowchart LR
  A[Inverter 1] --> C[Template helper: total production]
  B[Inverter 2] --> C
  C --> D[PV Payback Card: production_energy_entity]
  E[Export meter] --> D
```

## Prerequisites

- Every inverter provides a cumulative energy sensor.
- Every energy sensor uses the same unit, such as `kWh`.
- Every sensor increases over time and does not reset daily.
- Replace the example entity IDs with your actual entity IDs.

## Example: two Hoymiles HM-1600 inverters

The following examples use exactly two Hoymiles HM-1600 inverters:

```text
sensor.hoymiles_hm_1600_1_energy_total
sensor.hoymiles_hm_1600_2_energy_total
```

Find the actual names in **Developer tools > States**.

## Name the combined site sensor

Use a name that describes the photovoltaic site, not inverter hardware.

- Name: `PV Production Site Total`
- Entity ID: `sensor.pv_production_site_total`

Avoid vendor names such as Hoymiles in this combined sensor's name or entity ID. The source entities can retain their vendor-specific IDs.

## Create the helper in the user interface

Home Assistant documents the current procedure in its [Template integration documentation](https://www.home-assistant.io/integrations/template/).

1. Open **Settings > Devices & services > Helpers**.
2. Select **Create helper** in the lower-right corner.
3. Select **Template**.
4. Select a **Sensor**.
5. Name the sensor `PV Production Site Total`.
6. Set the unit to `kWh`.
7. Set the device class to `Energy`.
8. Set the state class to `Total increasing`.
9. Paste this state template.

```jinja
{{
  states('sensor.hoymiles_hm_1600_1_energy_total') | float(0)
  + states('sensor.hoymiles_hm_1600_2_energy_total') | float(0)
}}
```

10. Save the helper.
11. Verify the new sensor in **Developer tools > States**.

State-based template sensors update when a referenced entity changes.

## Workflow overview

```mermaid
flowchart TD
  A[Settings] --> B[Devices & services]
  B --> C[Helpers]
  C --> D[Create helper]
  D --> E[Template]
  E --> F[Sensor]
  F --> G[Name, kWh, Energy, Total increasing]
  G --> H[Paste the state template]
  H --> I[Create]
```

## YAML alternative

Use YAML if the user interface does not expose an option you need.

Add this block to your Template configuration.

```yaml
template:
  - sensor:
      - name: "PV Production Site Total"
        unique_id: pv_production_site_total
        device_class: energy
        state_class: total_increasing
        unit_of_measurement: kWh
        state: >
          {{
            states('sensor.hoymiles_hm_1600_1_energy_total') | float(0)
            + states('sensor.hoymiles_hm_1600_2_energy_total') | float(0)
          }}
```

See the [Home Assistant templating documentation](https://www.home-assistant.io/docs/templating/) for further template details.

## Use the helper in PV Payback Card

Use the combined production sensor as the production input.

```yaml
type: custom:pv-payback-card
production_energy_entity: sensor.pv_production_site_total
export_energy_entity: sensor.pv_export_total
```

The card calculates self-consumption as production minus export.

## Avoid common errors

- Use energy sensors, not power sensors in watts.
- Do not use counters that reset every day.
- Use the same unit for every inverter.
- Use the combined sensor only as `production_energy_entity`.
- Test the template first in **Developer tools > Template**.

If a counter has reset, update the card baseline or use a stable cumulative helper.
