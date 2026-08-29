# Correct configuration after replacing an energy meter

PV Payback Card normally subtracts a baseline from each cumulative energy counter. A negative baseline can carry energy from a replaced counter into the new counter.

This keeps the complete accounting period without creating another helper or editing historical Home Assistant statistics.

## How baselines work

For a direct self-consumption sensor, the card uses:

```text
accounted self-consumption = current self-consumption - self_consumption_baseline
```

For production-based input, the card uses:

```text
accounted production = current production - production_energy_baseline
accounted export = current export - export_energy_baseline
self-consumption = accounted production - accounted export
```

A positive baseline removes energy recorded before `start_date`. A negative baseline adds energy carried forward from an old counter.

## Calculate the baseline after a replacement

First calculate the energy recorded by the old counter during the card's accounting period:

```text
old-period energy = old final reading - old reading at start_date
```

Then calculate the baseline for the new counter:

```text
new baseline = new counter initial reading - old-period energy
```

When the new counter starts at `0 kWh`, the baseline is the negative old-period energy.

## Example: production counter replaced at 20,000 kWh

Assume these values:

- The card's `start_date` matches the old counter's `0 kWh` reading.
- The old production counter reached `20,000 kWh`.
- The replacement counter started at `0 kWh`.
- The replacement counter currently shows `650 kWh`.
- The export counter was not replaced.

Use this configuration:

```yaml
type: custom:pv-payback-card
start_date: "2024-01-01"
production_energy_entity: sensor.pv_production_total
production_energy_baseline: -20000
export_energy_entity: sensor.pv_export_total
export_energy_baseline: 0
```

The card calculates the accounted production as follows:

```text
650 kWh - (-20,000 kWh) = 20,650 kWh
```

It then subtracts the accounted export to calculate self-consumption.

## Example: the old counter already had a reading at start_date

Do not always negate the old counter's final reading. Only carry the energy recorded after the card's `start_date`.

Assume these values:

- Old reading at `start_date`: `5,000 kWh`
- Old final reading: `20,000 kWh`
- New counter initial reading: `0 kWh`

Calculate:

```text
old-period energy = 20,000 - 5,000 = 15,000 kWh
production_energy_baseline = 0 - 15,000 = -15,000 kWh
```

Use:

```yaml
production_energy_baseline: -15000
```

## Export or direct self-consumption counter replacements

Use the same method for the other input models.

For a replaced export counter:

```yaml
export_energy_baseline: -5000
```

For a replaced direct self-consumption counter:

```yaml
self_consumption_baseline: -12000
```

Calculate each value from that counter's old-period energy. Do not reuse a production value for export or self-consumption.

## Replacement counter with a non-zero initial reading

Some replacement counters do not start at zero. Include their initial reading in the formula.

Example:

```text
new counter initial reading = 250 kWh
old-period energy = 20,000 kWh
new baseline = 250 - 20,000 = -19,750 kWh
```

Use:

```yaml
production_energy_baseline: -19750
```

## Several counter replacements

Add the energy recorded by every previous counter since `start_date`. Then subtract that total from the current counter's initial reading.

Keep a written record of every final and initial counter reading. This makes later baseline corrections reproducible.

## Verify the result

1. Save the card configuration.
2. Confirm the displayed production-derived self-consumption and export values.
3. Compare them with the documented old and new counter readings.
4. Use a decimal point for fractional `kWh` values.
5. Correct the individual baseline when only one counter was replaced.

Changing a baseline creates a new browser cache scope. The card can therefore accept the lower reading from a replacement counter instead of retaining the previous higher reading.

Negative baselines are supported starting with PV Payback Card `v0.3.3`.
