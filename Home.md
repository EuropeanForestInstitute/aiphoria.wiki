Welcome to the aiphoria wiki!

**aiphoria** is an open-source Python package for dynamic material flow analysis
(DMFA) of wood. It follows wood from harvest through processing to products
such as buildings, furniture, and paper, and calculates how much carbon these
products store over time. You describe your system in an Excel file, so no
programming is needed.

> NOTE: The scenario file format changed slightly in aiphoria v1.1.0.
> If you have scenario files made with an older version, see [[Upgrading from older versions]].

# Where to start

**New to aiphoria?**
1. [[Installation]]
2. [[Quick start]]: run the example in a few minutes
3. [[How aiphoria works]]: the ideas behind the model

**Building your own model?**
1. Read the Concepts pages: [[Processes, flows and stocks|Processes flows and stocks]], [[Indicators]], [[Scenarios and scenario modes]]
2. Start from the example file and follow [[The scenario file]] and the sheet pages
3. Run it: [[Running your own scenario]]
4. Look at the results: [[Output files]] and [[Interactive visualizations]]

Something not working? See [[Troubleshooting]].

# Documentation

**Getting started**
- [[Installation]]
- [[Quick start]]
- [[Running your own scenario]]

**Concepts**
- [[How aiphoria works]]
- [[Processes, flows and stocks|Processes flows and stocks]]
- [[Indicators]]
- [[Scenarios and scenario modes]]

**Building a scenario file**
- [[The scenario file]]
- [[Settings sheet]]
- [[Processes sheet]]
- [[Flows sheet]]
- [[Scenarios sheet]]
- [[Other sheets]]

**Results**
- [[Output files]]
- [[Interactive visualizations]]

**Help**
- [[Upgrading from older versions]]
- [[Troubleshooting]]
- [Contributing](https://github.com/EuropeanForestInstitute/aiphoria/blob/main/CONTRIBUTING.md)

# Downloadable data files
- [Example scenario](assets/example_scenario.zip)
- [Empty scenario template](assets/empty_scenario.zip) (a clean starting point for a new scenario file)

# Funding
aiphoria developers receive funding from the following European Union's Horizon Europe Research and Innovation Programmes:
- [**ForestPaths**](https://forestpaths.eu/) (ID No 101056755)
- [**Monifun**](https://www.monifun.eu/) (ID No 101134991)
- [**eco2adapt**](https://www.eco2adapt.eu/) (ID No 101059498)

# License
aiphoria is released under the permissive [MIT license](https://choosealicense.com/licenses/mit/), which allows
commercial use, distribution, modification, and private use. The license is in `LICENSE`.

aiphoria uses the following third-party libraries:
- Stock calculations: [ODYM](https://github.com/IndEcol/ODYM), license in `lib/LICENSE`
- Network graph: [ECharts](https://github.com/apache/echarts), license in `assets/network_graph/ECHARTS_LICENSE`
- Sankey graph: [PlotlyJS](https://github.com/plotly/plotly.js), license in `assets/datavisualizer/LICENSE`
