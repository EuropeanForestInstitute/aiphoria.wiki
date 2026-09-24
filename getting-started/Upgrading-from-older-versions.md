The scenario file format changed slightly in **aiphoria v1.1.0**: some comment-like columns were removed from the
Processes and Flows sheets.

> If you are new to aiphoria, you can skip this page. The example scenario and empty template for v1.1.0 and later
> are already updated.

# Quickest way to upgrade an old file

You do not need to delete columns. Tell aiphoria to skip the old ones:

1. In the Settings sheet, add the parameter `version` with the value `2`.
2. Change `ignore_columns_processes` to `A,G,J,K,L,M,N`.
3. Change `ignore_columns_flows` to `A,B,C,D,E,F,G,M,N`.

If `version` is missing, aiphoria stops with a message pointing to this change.

# Columns read in v1.1.0 and later

After ignored columns are skipped, the columns must come in this order.

**Processes sheet**
1. Process
2. Process location
3. Process ID
4. Transformation stage
5. Lifetime
6. Distribution type
7. Distribution parameters
8. Comment
9. Normalized X
10. Normalized Y
11. Label shown in graph

**Flows sheet**
1. Source process ID
2. Target process ID
3. Value
4. Unit
5. Year
6. Optional indicators, always in pairs: conversion factor (header `Name (unit)`), then comment. Repeat for each
   indicator.

See [[Processes sheet]], [[Flows sheet]], and [[Indicators]] for details.

---
Next: [[Troubleshooting]]
