# Seasonality and discounting

PV Payback Card provides two optional ways to refine the estimated payback date:

- Location-based seasonality models the changing solar potential throughout the year.
- Annual discounting reduces the present value of benefits received later.

Both features are disabled by default. You can enable them independently or together.

## Location-based seasonality

Enable the seasonal forecast with:

```yaml
use_location_seasonality: true
```

No additional location setting is required. The card reads the latitude from the configured Home Assistant location.

The calculation runs entirely in the browser. It does not send the location to an external service and makes no network request.

The card estimates the accumulated solar potential between `start_date` and today. It divides the observed benefit by that potential. The result provides a benefit value per solar-potential unit for forecasting future days.

Future daily contributions follow a latitude-based seasonal curve. Northern and southern latitudes receive opposite seasonal patterns.

The card falls back to the linear forecast when:

- `use_location_seasonality` is disabled.
- Home Assistant has no valid latitude or longitude.
- The seasonal calculation cannot produce a valid result.

## Annual discounting

Enable annual discounting and provide a percentage rate:

```yaml
apply_annual_discount: true
annual_discount_rate: 3
```

Enter the rate as a percentage, not a fraction. For example, `3` means 3%, while `0.03` means 0.03%.

The card discounts every daily cashflow from `start_date`. It uses 365.2425 days per year for the time calculation.

A positive rate reduces the current value of older and future benefits. It can delay the estimated payback date. A sufficiently high rate can prevent payback within the forecast limit.

Setting only `annual_discount_rate` does not change the main card. You must also set `apply_annual_discount: true`.

The former `use_historical_statistics` option remains supported for existing configurations. New configurations should use `apply_annual_discount`.

## Home Assistant recorder statistics

When discounting is active, the card requests daily `sum` statistics through the Home Assistant recorder WebSocket API. It never requests raw history.

The card renders immediately with an even daily approximation. It updates after recorder statistics arrive.

The browser shares one successful or failed request for the same sources, `start_date`, and completed end date during its session. This limits repeated recorder work when the card renders again.

The approximation remains active when statistics are missing, recorder is unavailable, or a request fails. Recorder retention and enabled long-term statistics determine which historical days are available.

## Combining both features

Use both refinements with:

```yaml
use_location_seasonality: true
apply_annual_discount: true
annual_discount_rate: 3
```

The card then distributes observed energy across seasonal daily weights and discounts each resulting daily benefit.

## Scenario comparison

Click the displayed benefit or estimated payback date to compare three scenarios:

- Linear only.
- With seasonality.
- With seasonality and discounting.

The comparison always calculates all three scenarios. It does not depend on which optional refinements are active on the main card.

When `annual_discount_rate` is not configured, the discounted comparison uses 3% and marks it as the default rate.

## Assumptions and limitations

The seasonal estimate assumes a constant relationship between solar production, self-consumption, and export. It does not model:

- Historical or forecast weather.
- Shading changes.
- Roof orientation or panel inclination.
- Changing electricity prices or feed-in tariffs.
- Maintenance and inverter replacement.
- Financing costs beyond the configured discount rate.
- Module degradation.

Use a Home Assistant helper that calculates cumulative monetary benefit when these assumptions require a more detailed model.
