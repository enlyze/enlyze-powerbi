# ENLYZE Power BI Integration

This Power BI Integration enables users of [ENLYZE](https://enlyze.com) to use their production data in Power BI. The project is based on the [Power Query Connector Development SDK](https://github.com/microsoft/vscode-powerquery-sdk).

## Features

The ENLYZE Power BI Integration currently supports querying the following resources:

- Sites
- Machines
- Production Runs (planned, running and finished) and their attributes
- Products
- Downtimes, downtime reasons and downtime catalogs
- Productivity Metrics for machines
- Variables and their timeseries
- SPARKs and their data sources

### Changes affecting existing reports in 0.4.0

- Production Runs includes planned runs. They have no `start` and no quantities yet, so filter on `state` if a report should only count running and finished runs.
- Sites has no `address` column anymore, since the API no longer returns it. Remove it from reports that reference it.
- Products `name` can be empty, as the API returns it.

## Installation

If you are looking for a more detailed guide, head over to [our docs](https://docs.enlyze.com/platform/power-bi/installation) (German only).

In order to get started with the ENLYZE Power BI Integration,

1. Download the `enlyze-powerbi.mez` file from the [Latest Release](https://github.com/enlyze/enlyze-powerbi/releases/latest/download/enlyze-powerbi.mez)
2. Follow the steps [described in the official documentation](https://learn.microsoft.com/en-us/power-bi/connect-data/desktop-connector-extensibility#custom-connectors).
3. Restart Power BI

## Usage Guide

If you want use the ENLYZE Power BI Integration, [our docs](https://docs.enlyze.com/platform/power-bi) are a great place to start (German only).

## Contributing

Check out [CONTRIBUTING.md](/CONTRIBUTING.md)
