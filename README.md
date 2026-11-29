# Innova Energie — Home Assistant Integration

[![hacs_badge](https://img.shields.io/badge/HACS-Default-41BDF5.svg)](https://github.com/hacs/integration)
[![GitHub release](https://img.shields.io/github/release/TonyWael/ha-innovaenergie.svg)](https://github.com/TonyWael/ha-innovaenergie/releases)

A Home Assistant custom integration for [Innova Energie](https://www.innovaenergie.nl) customers. Pulls electricity and gas data from the [mijn.innovaenergie.nl](https://mijn.innovaenergie.nl) portal into Home Assistant, including live usage, meter positions, costs, and current tariff rates.

---

## What it provides

**19 sensors** across electricity and gas:

| Sensor | Unit | Description |
|--------|------|-------------|
| Electricity supply | kWh | Electricity consumed from grid (yesterday) |
| Electricity return | kWh | Electricity returned to grid / solar (yesterday) |
| Electricity net usage | kWh | Net consumption after solar return (yesterday) |
| Electricity last reading | kWh | Most recent hourly consumption reading |
| Electricity this month | kWh | Running total for the current month |
| Electricity meter position | kWh | Cumulative meter reading (high + low tariff combined) |
| Electricity high tariff | EUR/kWh | Current normaaltarief incl. all taxes |
| Electricity low tariff | EUR/kWh | Current daltarief incl. all taxes |
| Electricity cost | EUR | Electricity cost (yesterday) |
| Electricity cost this month | EUR | Electricity cost month-to-date |
| Gas usage | m³ | Gas consumed (yesterday) |
| Gas last reading | m³ | Most recent hourly gas reading |
| Gas this month | m³ | Running total for the current month |
| Gas meter position | m³ | Cumulative meter reading |
| Gas tariff | EUR/m³ | Current gas rate incl. all taxes |
| Gas cost | EUR | Gas cost (yesterday) |
| Gas cost this month | EUR | Gas cost month-to-date |
| Total cost | EUR | Total energy cost (yesterday) |
| Total cost this month | EUR | Total energy cost month-to-date |

All sensors include a `data_date` attribute indicating which date the data is sourced from.

> **Note:** Usage and cost data reflects the most recently completed day (typically yesterday), as Innova Energie's API provides data with a ~1 day lag.

---

## Requirements

- Home Assistant 2025.11 or newer
- An active [Innova Energie](https://www.innovaenergie.nl) account with access to [mijn.innovaenergie.nl](https://mijn.innovaenergie.nl)
- Your Innova Energie **username** (this may be a numeric customer number, not necessarily an email address) and **password**

---

## Installation

### Via HACS (recommended)

1. Open HACS in Home Assistant
2. Go to **Integrations**
3. Click the menu (⋮) and choose **Custom repositories**
4. Add `https://github.com/TonyWael/ha-innovaenergie` as an **Integration**
5. Search for **Innova Energie** and install it
6. Restart Home Assistant

Once it is available in the HACS default repository, you can find it directly by searching "Innova Energie" in HACS without adding a custom repository.

### Manual installation

1. Download the latest release from the [releases page](https://github.com/TonyWael/ha-innovaenergie/releases)
2. Copy the `custom_components/innovaenergie` folder into your Home Assistant `config/custom_components/` directory
3. Restart Home Assistant

---

## Configuration

1. Go to **Settings → Devices & Services → Add Integration**
2. Search for **Innova Energie**
3. Enter your username and password for mijn.innovaenergie.nl
4. Click **Submit**

The integration will automatically discover your electricity and gas contracts, EAN codes, and tariff rates.

---

## Energy Dashboard

The integration imports hourly usage and costs into Home Assistant's long-term statistics for the built-in **Energy Dashboard**. Each hour is placed at its real time, even though Innova Energie publishes data about one day late.

| Statistic | Unit | Use in the Energy Dashboard |
|-----------|------|-----------------------------|
| `innovaenergie:electricity_consumption` | kWh | Grid consumption |
| `innovaenergie:electricity_cost` | EUR | Cost of grid consumption |
| `innovaenergie:gas_consumption` | m³ | Gas consumption |
| `innovaenergie:gas_cost` | EUR | Cost of gas consumption |

Costs are Innova Energie's actual hourly costs, including fixed costs and tax discounts.

To configure:
1. Go to **Settings → Dashboards → Energy**.
2. Under **Electricity grid**, add a grid connection and select **Innova Energie electricity consumption**.
3. For costs, choose **Use an entity tracking the total costs** and select **Innova Energie electricity cost**.
4. Under **Gas consumption**, select **Innova Energie gas consumption**, and select **Innova Energie gas cost** for costs.

Do not use the sensors (for example `Electricity meter position` or `Electricity supply`) in the Energy Dashboard. Meter positions are occasional readings, and the daily sensors reset every day, so the dashboard would show no usage.

### History

On first setup, the integration imports all available history in the background, which takes a few minutes:

- **Last 60 days:** one value per hour.
- **Older months:** one value per day. Day views of these dates show the whole day in one bar at midnight. Week, month, and year views are correct.

To run the import again, use the **Innova Energie: Import history** action (`innovaenergie.import_history`) in **Developer Tools → Actions**. It clears the Innova Energie statistics and rebuilds them.

Return to grid (solar) is not imported yet, because the hourly data has no separate return values.

---

## Data refresh

The integration polls Innova Energie's API every **hour**. Innova Energie updates usage data approximately once per hour, with a ~1 day lag for daily totals.

---

## Troubleshooting

Enable debug logging by adding this to your `configuration.yaml`:

```yaml
logger:
  logs:
    custom_components.innovaenergie: debug
```

Then restart Home Assistant and check **Settings → System → Logs** (click **Home Assistant Core**).

Common issues:
- **"Invalid username or password"** — verify your credentials on [mijn.innovaenergie.nl](https://mijn.innovaenergie.nl). Note that your username may be a numeric customer number.
- **Sensors show "Unknown"** — the first poll may not have completed yet; wait up to 1 hour or reload the integration via **Settings → Devices & Services → Innova Energie → Reload**.
- **Tariff sensors show "Unknown"** — the integration needs at least one successful authentication cycle to discover contract UUIDs. Reload the integration.

---

## Contributing

Pull requests and bug reports are welcome. Please open an issue before submitting large changes.

---

## License

MIT License — see [LICENSE](LICENSE) for details.
