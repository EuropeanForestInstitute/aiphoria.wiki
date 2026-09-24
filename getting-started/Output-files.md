After a run, the output folder looks like this (example scenario):

```
aiphoria_example/
├── combined_sankey.html                 interactive Sankey graph, all scenarios
├── combined_scenario_data.xlsx          processes, flows and mass balance, all scenarios
├── Baseline/
│   ├── network_graph.html               interactive network graph
│   ├── Baseline_dynamic_stocks.xlsx     stocks by cohort, totals, changes and outflows
│   ├── Baseline_annual_co2_removal_by_stock.csv
│   ├── Baseline_annual_co2_removal_by_product.svg
│   ├── Baseline_annual_net_emitter_flags.csv
│   ├── Baseline_steady_state_periods.csv
│   ├── Baseline_stock_plots_by_product.svg
│   ├── Baseline_inflows_to_<process>.csv / .svg
│   └── ...
└── <alternative scenario name>/
    └── (the same files for each alternative scenario)
```

There is one sub-folder for the baseline and one for every alternative scenario.

# Where do I find…

| I want… | File | Where in the file |
|---|---|---|
| All flow values, for every year and scenario | `combined_scenario_data.xlsx` | sheet `Flows` (baseline value and one column per indicator) |
| Whether each process balances | `combined_scenario_data.xlsx` | sheet `Mass balance` |
| Total stock per product, in the baseline unit and per indicator (e.g. carbon) | `<scenario>_dynamic_stocks.xlsx` | sheet `Total_stock` (column `Indicator`) |
| Yearly change in each stock | `<scenario>_dynamic_stocks.xlsx` | sheet `Total_stock_change` |
| Yearly outflow from each stock | `<scenario>_dynamic_stocks.xlsx` | sheet `Total_stock_outflow` |
| Stock and outflow by cohort (year of entry) | `<scenario>_dynamic_stocks.xlsx` | sheets ending in `s_by_c_…` (stock) and `o_by_c_…` (outflow) |
| Annual CO2 removals or emissions per stock | `<scenario>_annual_co2_removal_by_stock.csv` | calculated from the `Carbon` indicator (see [[Indicators]]) |
| Years in which a stock is a net emitter | `<scenario>_annual_net_emitter_flags.csv` | |
| Periods in which a stock is in steady state | `<scenario>_steady_state_periods.csv` | |
| Inflows to selected processes | `<scenario>_inflows_to_<process>.csv` and `.svg` | only for processes listed in `visualize_inflows_to_processes` |
| Quick plots of stocks and CO2 | `*_stock_plots_by_product.svg`, `*_annual_co2_removal_by_product.svg` | open in a web browser |
| Flows through the system, year by year | `combined_sankey.html` | see [[Interactive visualizations]] |
| The system as a network of processes | `<scenario>/network_graph.html` | see [[Interactive visualizations]] |

> NOTE:
> - The CO2 results are calculated from the indicator named `Carbon` and `conversion_factor_c_to_co2`. Keep that
>   indicator name if you want CO2 results.
> - The network graph is created only if `create_network_graphs` is `TRUE`, and the Sankey graph only if
>   `create_sankey_charts` is `TRUE`.
> - Virtual flows (unreported flows, or gaps in unconstrained scenarios) appear in the `Flows` sheet with process
>   IDs starting with `VP_`.

---
Next: [[Interactive visualizations]]
