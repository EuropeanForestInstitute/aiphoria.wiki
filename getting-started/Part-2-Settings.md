aiphoria uses Excel files for storing scenario data. Main benefits for using Excel workbook is
- Keeping file count at minimum = only one settings file 
- Allows storing all required data within one file = one sheet for one type of data
- Allows to do data validation in settings file = makes scenario configuration for user easier

> NOTE: Scenario file format has changed slightly in aiphoria v1.1.0.
> Old scenarios now contain columns that should be skipped when aiphoria reads the scenario file.
> All other columns than those mentioned below must be marked as ignored. You can also check the updated scenario file [here](assets/example_scenario.zip)
> 
> Fastest way to upgrade old scenario file is to follow these steps:
> 1) Add parameter **version** to Settings-sheet with value **2**
> 2) Change values for parameter **ignore_columns_processes** to **A,G,J,K,L,M,N**
> 3) Change values for parameter **ignore_columns_flows** to **A,M,N**
> 
> Here is a list of columns that are required for Processes-sheet (order of columns is important!):
> - Process
> - Process location
> - Process ID
> - Transformation stage
> - Lifetime
> - Distribution type
> - Distribution parameters
> - Comment
> - Normalized X
> - Normalized Y
> - Label shown in graph
> 
> Here is a list of columns that are required for Flows-sheet (order of columns is important!):
> - Source proces
> - Transformation stage
> - Source process location
> - Target proces
> - Transformation stage
> - Target process location
> - Source ID
> - Target ID
> - Value
> - Unit
> - Year
> - (Optional, must came in pairs (part 1/2)) First Indicator conversion factor (column name is the Indicator name) 
> - (Optional, must came in pairs (part 2/2)) First Indicator comment
> - (Optional, must came in pairs (part 1/2)) Second Indicator conversion factor (column name is the Indicator name) 
> - (Optional, must came in pairs (part 2/2)) Second Indicator comment
> - (Optional, must came in pairs (part 1/2)) ... 
> - (Optional, must came in pairs (part 2/2)) ...

When getting to know how the data is defined it's easier to modify the existing scenario and then introduce changes.<br>
The example scenario can be downloaded [here](https://github.com/EuropeanForestInstitute/aiphoria/wiki/assets/example_scenario.zip).<br>
> NOTE: Clear benefit of using the example scenario as a base template is that the example scenario contains the Excel data validation 
already included so rudimentary error-checking is already done in Excel-side before trying to run the scenario

# Filling data for Processes
- It's advised to NOT use spaces in process names because that might cause issues when trying to run the scenario
- aiphoria internally generates Process ID from name and transformation stage

# Filling data for Flows
Refer to example scenario how the data is defined 
- It's advised to NOT use spaces in flow names because that might cause issues when trying to run the scenario
- aiphoria internally generates Flow ID from source process ID and target process ID separated by space

# Filling data for Stock lifetime overrides
Refer to example scenario how the data is defined 

# Filling data for Scenarios
Refer to example scenario how the data is defined 

Example scenario file contains multiple sheets:

| Sheet name                 | Description                                         |
|----------------------------|-----------------------------------------------------| 
| Settings                   | Contains scenario settings                          |
| Processes                  | Contains data for processes                         |
| Flows                      | Contains data for flows                             |
| Stock lifetime overrides   | Contains data for stock lifetime overrides          |
| Process positions          | Contains process positions for Sankey graph         |
| Scenarios                  | Contains alternative scenario definitions           |
| Colors                     | Contains color data for transformation stages       |
| Data validation parameters | Contains data for checking values inside Excel file |

> NOTE: Sheet named **Data validation parameters** is only used for value validation inside Excel<br> 


These sheet names can be changed using parameters:

| Sheet name               | Parameter name                      |
|--------------------------|-------------------------------------|
| Processes                | sheet_name_processes                |
| Flows                    | sheet_name_flows                    |
| Process positions        | sheet_name_process_positions        |
| Stock lifetime overrides | sheet_name_stock_lifetime_overrides |
| Scenarios                | sheet_name_scenarios                |
| Colors                   | sheet_name_colors                   |


# Settings-sheet

| Parameter name                          | Is required? | Description                                                                                                                                                                                |
|-----------------------------------------|--------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| sheet_name_processes                    | Yes          | Sheet name that contains data for Processes, e.g. (Processes)                                                                                                                              |
| ignore_columns_processes                | Yes          | Ignore Excel columns defined in the list when reading data from Processes sheet. Each column name must be separated by comma (',')                                                         |
| skip_num_rows_processes                 | Yes          | Number of rows to skip when reading data for Processes (e.g. 2). NOTE: Header row must be the first row to read!                                                                           |
| sheet_name_flows                        | Yes          | Sheet name that contains data for Flows, (e.g. Flows)                                                                                                                                      |
| ignore_columns_flows                    | Yes          | Ignore Excel columns defined in the list when reading data from Flows sheet. Each column name must be separated by comma (',')                                                             |
| skip_num_rows_flows                     | Yes          | Number of rows to skip when reading data for Processes (e.g. 2). NOTE: Header row must be the first row to read!                                                                           |
| start_year                              | Yes          | Starting year of the model                                                                                                                                                                 |
| end_year                                | Yes          | Ending year of the model, included in in time range                                                                                                                                        |
| detect_year_range                       | Yes          | Detect the year range automatically from file                                                                                                                                              |
| use_virtual_flows                       | Yes          | Use virtual flows. If enabled, creates missing flows for Processes that have imbalance of input and output flows i.e. unreported flows                                                     |
| virtual_flows_epsilon                   | Yes          | If using virtual flows, create virtual flow to process if process total inputs and outputs difference is greater than this value                                                           |
| baseline_value_name                     | Yes          | Baseline value name. Name of the value type that is used as baseline e.g. "Solid wood equivalent"                                                                                          |
| baseline_unit_name                      | Yes          | Baseline unit name. This is used with relative flows when exporting flow data to CSVs.                                                                                                     |
| conversion_factor_c_to_co2              | No           | Conversion factor from C to CO2                                                                                                                                                            |
| fill_missing_absolute_flows             | No           | Fill in missing timestep with the last timestep provided by the user. Default value is True                                                                                                |
| fill_missing_relative_flows             | No           | Fill in missing timestep with the last timestep provided by the user. Default value is True                                                                                                |
| fill_method                             | No           | Fill method if either fill_missing_absolute_flows or fill_missing_relative_flows is enabled                                                                                                |
| use_scenarios                           | No           | Run alternative scenarios defined on the scenarios sheet. Defaults to True if not defined in settings file.                                                                                |
| scenario_type                           | No           | Scenario type (Constrained / Unconstrained)                                                                                                                                                |
| sheet_name_scenarios                    | No           | Sheet name that contains scenarios (flow variations)                                                                                                                                       |
| ignore_columns_scenarios                | No           | Ignore Excel columns defined in the list when reading data from Scenarios. Each column name must be separated by comma (',')                                                               |
| create_network_graphs                   | No           | Create network graphs to visualize process connections for each scenario                                                                                                                   |
| create_sankey_charts                    | No           | Create Sankey charts for each scenario                                                                                                                                                     |
| visualize_inflows_to_processes          | No           | Create inflow visualization and export data for process IDs defined in here. Each process ID must be separated by comma (',')                                                              |
| sheet_name_colors                       | No           | Sheet name that contains data for transformation stage colors (e.g. Colors)                                                                                                                |
| ignore_columns_colors                   | No           | Ignore Excel columns defined in the list when reading data from Colors sheet. Each column name must be separated by comma (',')                                                            |
| prioritize_locations                    | No           | Priotize flows based on their location (e.g., Export). This functionality prioritizes / reduces exports from entering the stock so they occur on the same timestep.                        |
| prioritize_transformation_stage         | No           | Priotize flows based on their transformation stage (e.g., Second). This functionality prioritizes / reduces the specific flows from entering the stock so they occur on the same timestep. |
| sheet_name_process_positions            | No           | Sheet name that contains data for process positions in normalized format (position data in range [0,1])                                                                                    |
| output_path                             | No           | Output directory where results are stored. NOTE: This is relative to the directory the you are running the script.                                                                         |
| include_metadata                        | No           | Include scenario file metadata to Sankey visualization (e.g. filename and file creation timestamp). Defaults to False.                                                                     |
| use_stock_lifetime_overrides            | No           | Use stock lifetime overrides (change stock lifetimes during evaluation)                                                                                                                    |
| sheet_name_stock_lifetime_overrides     | No           | Sheet name that contains stock lifetime overrides.                                                                                                                                         |
| ignore_columns_stock_lifetime_overrides | No           | Ignore Excel columns defined in the list when reading data from Stock lifetime overrides sheet. Each column name must be separated by comma (',')                                          |
| skip_num_rows_stock_lifetime_overrides  | No           | Number of rows to skip when reading data for Stock lifetime overrides (e.g. 2). NOTE: Header row must be the first row to read!                                                            |

Example scenario file has the same descriptions as seen here: that file can be used as template when creating new scenarios.<br>
> NOTE: If parameter is not required then it can be left out: in that case internal default value is used.<br>

---
# Processes-sheet
[[sheet_processes.png]]

In this sheet you define process properties (e.g. name, transformation stage, stock type)<br>

Here is breakdown of columns in Process-sheet:

The most important columns in the example scenario file are as follows:
- Column A:
  - Ignored / not used
  - Can be used as comment field
> NOTE: List of columns to ignore while aiphora reads the settings file can be defined in the Settings-sheet
- Column B - Process
  - Name of the process
<br><br>
- Column C - Process location
  - Location name where process is located, used as part of process ID
<br><br>
- Column D - Process ID
  - Process ID, process unique identifier and used internally when solving flows
  - NOTE: Must be unique 
<br><br>
- Column E - Transformation stage
  - Transformation stage where process belongs
  - Process and flow colors are based on the transformation stage in interactive visualizations
<br><br>
- Column F - Lifetime
  - Process lifetime
  - Process will become stock if lifetime > 0
<br><br>
- Column G - Lifetime source
  - Comment field about lifetime, can contain arbitrary text
<br><br>
- Column H - Distribution type
  - Stock distribution parameter (defines how stock "behaves")
  - Options:
    - Fixed
    - Normal
    - LogNormal
    - FoldedNormal
    - Weibull
    - Simple
    - LandfillDecayWood
    - LandfillDecayPaper 
<br><br>
- Column I - Distribution parameters
  - Parameters for stock distribution function
<br><br>
- Column J - Wood content
  - Comment field, can contain arbitrary text
<br><br>
- Column K - Wood content source
  - Comment field, can contain arbitrary text
<br><br>
- Column L - Density
  - Comment field, can contain arbitrary text
<br><br>
- Column M - Density source
  - Comment field, can contain arbitrary text
<br><br>
- Column N - Modelling status
  - Comment field, can contain arbitrary text
<br><br>
- Column O - Comment
  - Comment field, can contain arbitrary text
<br><br>
- Column P - Normalized X
  - Process normalized X position, can be left empty
  - NOTE: If "Process position"-sheet is defined then uses process position from that sheet
<br><br>
- Column Q - Normalized Y
  - Process normalized Y position, can be left empty
  - This is overridden by position defined in Process position -sheet
  - NOTE: If "Process position"-sheet is defined then uses process position from that sheet
<br><br>
- Column R - Label shown in graph
  - Process label shown in network graph and in Sankey chart 
<br><br>
    
> NOTE: Processes with lifetime = 0 are processes where inflow and outflow happens during the same timestep and therefore those are not stocks.<br>
> Stock is just a process with defined lifetime. Depending on the selected distribution type, stock can be thought as a process with delayed outflows.
> For example with "Fixed" distribution type this is easy to see because lifetime works as a delay so that the inflows and outflowing from the process after the lifetime amount of years.

---
# Flows-sheet
[[sheet_flows.png]]

In this sheet you can define data for flows used in scenario.<br>
Each year represents separate graphs and only flows that have the same year are part of that graph.<br>
aiphoria can automatically fill flows for missing years if flow data exists only part of the selected simulation year range.

> NOTE: To use automatic filling method following parameters in Settings-sheet:
> - **fill_method**
> - **fill_missing_absolute_flows**
> - **fill_missing_relative_flows**

Here is breakdown of columns in Flows-sheet:
- Column A - Ignored (see Settings-sheet and parameter **ignore_columns_flows**)
  - Comment field, can contain arbitrary text 
<br><br>
- Column B - Source process name
  - Name of the source process
  - NOTE: Must match with the name for process ID defined in Process-sheet
<br><br>
- Column C - Transformation stage (for source process)
  - Source process transformation stage
  - NOTE: Must match with the transformation stage defined for process in Processes-sheet
  - NOTE: Excel XLOOKUP-function is used to get data from Processes-sheet using value in Source ID-column  
<br><br>
- Column D - Source process location
  - Source process location
  - NOTE: Must match with the location for process ID defined in Processes-sheet 
<br><br>
- Column E - Target process name
  - Name of the target process
  - NOTE: Must match with the name for process ID defined in Process-sheet
<br><br>
- Column F - Transformation stage (for target process)
  - Target process transformation stage
    - Name of the target process transformation stage
    - NOTE: Must match with the transformation stage defined for process in Processes-sheet
    - NOTE: Excel XLOOKUP-function is used to get data from Processes-sheet using value in Source ID-column  
<br><br>
- Column G - Target process location
  - Target process location
  - NOTE: Must match with the location for process ID defined in Processes-sheet 
<br><br>
- Column H - Source ID
  - Flow source process ID - process ID where flow is coming from
    - Process ID must match with the process ID defined in Processes-sheet
  - NOTE: Example scenario uses cell formula for creating process ID 
<br><br>
- Column I - Target ID
  - Flow target process ID - process ID where flow is going to 
    - Process ID must match with the process ID defined in Processes-sheet
  - NOTE: Example scenario uses cell formula for creating process ID 
<br><br>
- Column J - Value
  - Flow value, represents baseline value (e.g. solid wood equivalent)
  - Value must be always positive number
    - Absolute values must be >= 0
    - Relative values must be in range [0, 100]
<br><br>
- Column K - Unit
  - Flow value unit name
  - Relative flow is defined by using '%', otherwise flow is absolute
  - NOTE: No automatic conversion between units are done, values in rows are used as text only
<br><br>
- Column L - Year
  - Year when flow happens
<br><br>
- Column M - Data source
  - Comment field, can contain arbitrary text 
<br><br>
- Column N - Data source comment
  - Comment field, can contain arbitrary text 
<br><br>
- Column O - Indicator name (here named as **Carbon (Mt)**)
  - Indicator name is defined by column title:
    - Indicator name is the part before parenthesis e.g. **Carbon**
    - Indicator unit is defined inside parenthesis e.g. **Mt**
  - Indicator conversion factor is defined for rows after the indicator name
    - Indicator conversion factor is multiplier from baseline e.g. value of 0.2 is 20% of baseline value
    - Default indicator conversion factor of 1.0 is used if row is left empty
  - NOTE: Indicators columns must always come in pairs and in this order:
    - Indicator name
    - Indicator comment
<br><br>
- Column P - Indicator name (here names as "Comment")
  - Defines indicator comment
  - Comment field, can contain arbitrary text
<br><br>
> NOTE: You can define multiple new indicators by adding two more columns for each new indicator needed:
> - First one defines the indicator conversion factor and indicator name with unit and
> - Second one is comment field
> 
> Error message is raised if indicator does not have the two required columns


---
## Background about flows
Flows represent one-way connection between processes and each flow will have source process and target process. There are two types of flows:
* absolute flows
* relative flows

## Absolute flow
Absolute flows represent constant values: these values are known before solving the system.<br>

## Relative flow
Relative flows represent unknown values and shares (as fraction of available outflow) that depends on other parts of the system.<br>

> NOTE: Relative flow should have value between 0 and 100%. Total sum of all relative outflows for one process should be 100%.
> When relative flow has value 100% it means **everything that is available after absolute outflows**.

> **Example about relative flows**
> 
> In this simplified scenario we know the absolute flows from "**Refining**" to "**Export**" but we don't know the value from "**Refining**" to "**Value added market**".<br>
> When solving the scenario relative flow from "**Refining**" to "**Value added market**" is going to be<br>
> 
> total_in = Total inflows "Refining" = 100 Mt<br>
> total_out_abs = Total absolute outflows from "Refining" = 23 Mt<br>
> total_out_rel = total_in - total_out_abs = 100 Mt - 23 Mt = 77 Mt<br>
> 
> All total relative outflows from "Refining" is therefore 77 Mt.<br>
> The relative flow value is the share of that value = 77 Mt * 100% = 77 Mt<br>
> 
> [[example_rel_flows.png]]

---
# Stock lifetime overrides - sheet
[[sheet_stock_lifetime_overrides.png]]

In this sheet you introduce change to stock lifetime during the evaluation. This is useful when stock lifetime changes
during long simulation (e.g. when advancements in technology increases in-use products lifetime).

Here is breakdown of columns in Stock lifetime overrides -sheet:
- Column A - Ignored (see Settings-sheet and parameter **ignore_columns_stock_lifetime_overrides**)
  - Comment field, can contain arbitrary text 
<br><br>
- Column B - Process ID
  - Name of the target process that contains stock
  - NOTE: Must match with the name for process ID defined in Process-sheet
<br><br>
- Column C - Lifetime
  - New stock lifetime (as whole number, number is rounded down and fractional part is ignored)
  - NOTE: Expects integer
<br><br>
- Column D - Start year (included)
  - Start year when new lifetime is introduced. This year is included in the time range.
<br><br>
- Column E - End year (included)
  - End year when new lifetime is introduced. This year is included in the time range.
<br><br>
- Column F - stddev
  - Stock distribution parameter for stddev (standard deviation)
  - NOTE: Used only in the following stock distribution types:
    - Normal
    - LogNormal
    - FoldedNormal
<br><br>
- Column G - shape
  - Stock distribution parameter for shape
  - NOTE: Used only in the following stock distribution types:
    - Weibull
<br><br>
- Column G - scale
  - Stock distribution parameter for scale
  - NOTE: Used only in the following stock distribution types:
    - Weibull
<br><br>
- Column G - conditition
  - Stock distribution parameter for condition
  - NOTE: Used only in the following stock distribution types:
    - LandfillDecayWood
    - LandfillDecayPaper
<br><br>
- Column H - Comment
  - Comment field, can contain arbitrary text 


---
# Process positions - sheet
[[sheet_process_positions.png]]

In this sheet you can define process positions for Sankey chart for every year.<br>
Process X and Y position values must in normalized form (in range 0. ... 1.0).<br>
Using normalized position values allows process positioning in Sankey graph to be resolution-independent.<br>

> NOTE: 
> You can use copy positions for all years easily from Sankey chart visualization by:
> 1) Open menu on top left corner (1)<br>
> 2) Clicking the button "Copy all position to clipboard"<br>
> 3) Select cell A1 in "Process positions" sheet and paste the results
> 
> [[example_copy_positions.png]]

---
# Scenarios-sheet

In this sheet you can define alternative scenarios by introducing flow variations to the baseline scenario and that way create new scenarios during run-time.<br>
[[sheet_scenarios.png]]

> NOTE: Alternative scenario means a baseline scenario that has been
> changed in some way, for example source flows are reduced by 50%.
> This feature is useful if want to analyse how system reacts when
> changes are introduced (e.g. how stock accumulation changes).

Flow modifications are localized to one process and has some requirements:
- Source process must be connected to target process by outflow
- The opposite target flow is sibling outflow of the targeted flow
  - Sibling outflow is a flow that is also outflow from source process but can target other processes

## How to use
Depending on the target flow type (absolute or relative), flow value can can be changed by either
- a) absolute value e.g. +10 units
- b) relative value e.g. +50% units

Flow value can be changed as follows:
- Absolute flows:
  - Change in delta: absolute value change (e.g. -5 units) or relative change (e.g. 50% units)
  - Target value: reach value during year range using function type for intermediate values
- Relative flows:
  - Change in delta: change the flow share by delta value
  - Target value: reach value during year range using function type for intermediate values
  
Here is breakdown of columns in Scenarios-sheet:
- Column A - Scenario name
  - Every flow modification with the same name will be used in the same scenario 
- Column B - Source process ID
  - Source process ID
- Column C - Target process ID
  - Target process ID
- Column D - Change in value (delta)
  - Flow value change during year range
    - NOTE: Depends on the change type and flow type
- Column E - Target value
  - Target value at the end year
- Column F - Change type (Value or % = proportional)
  - Value: absolute change in units or proportional change in values   
- Column G - Start year (included)
  - Start year for flow modification. Start year is include in the year range
- Column H - End year (included)
  - End year for flow modification. End year is included in the range
- Column I - Function type
  - Function type to modify flow value during year range
    - Options:
      - Constant
      - Linear
      - Exponential
      - Sigmoid
- Column J - Apply to targets
  - Should apply flow modification also to target flows (either siblings or target flows defined)?
  - Defaults to TRUE
  - NOTE: This can be used to only modify source-to-target flow without applying changes to other flows
- Column K - Target process ID (where the opposite change is applied)
  - Must be sibling outflows from the same source process where target value is applied 
  - There could be multiple of these columns defined: these columns contains process ID where the opposite effect is applied,
    otherwise introducing changes to system would cause mass imbalance to system and that would appear is missing or unreported flows.
  - Target process ID must be connected to source process ID
  - NOTE: If these columns are empty then opposite change is applied to all sibling outflows


## Background

Alternative scenarios are introduced by giving name for the flow modification in Scenarios-sheet: all rows using the same scenario name belong to the same scenario.<br>
Flow data as it is in Excel file represents the baseline scenario and alternative scenarios are dynamically created in run-time by applying flow modifications on top of baseline scenario.<br>

For example:

| Scenario   | Source process ID | Target process ID | Change in value (delta) | Target value | Change type | ...  |
|------------|-------------------|-------------------|-------------------------|--------------|-------------|------|
| Scenario 1 | P1                | P2                | 50                      |              | %           | ...  |
| Scenario 1 | P1                | P2                | 50                      |              | %           | ...  |
| Scenario 2 | P0                | P1                | 25                      |              | %           | ...  |

This configuration will create alternative scenarios so total of 3 scenarios are created during run-time:
- Baseline
- Scenario 1
- Scenario 2

> NOTE: Baseline scenario is always created with the name "Baseline" to output directory 

[[example_scenarios.png]]

Processing order during run-time is as follows:
1) Solve baseline scenario
2) For every new scenario defined in Scenarios-sheet
   - Copy baseline scenario data as base for new alternative scenario
   - Apply all flow modifications for this new alternative scenario from Scenarios-sheet 
   - Solve new alternative scenario
  

## Scenario example
In the example scenario there is one alternative scenario ("Reduce sawmilling residues by 50%") so let's break down how it works:<br>
Value for flow between Sawmilling:FI and Residues:FI will be changed by -50% during the years 2025 - 2030 in linear fashion.<br>
Function type **Linear** means that the flow value will be interpolated between the values in 2025 and 2030. Because
this rule is targeting absolute flow then that flow value will change from 10 Mm3 SWE to 5 Mm3 SWE in that time.

Previous part: [[Part 1 Usage]]<br>
Next part: [[Part 3 Visualization]]<br>

