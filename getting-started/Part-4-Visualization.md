aiphoria can generate two types interactive visualizations:
- Network graph
- Sankey graph

Network graphs allows to see the system with it's connection in one glance.<br>
Sankey graph allows to see the relative flow magnitude differences easily.<br>
You can toggle generating these graphs with the following settings
- create_network_graphs
- create_sankey_charts

# Network graph
[[viz_network_graph.png]]

This graph is generated separately for each scenario and results are stored in the sub-directory inside
output directory.<br>
You can see detailed information of the processes and flows by hovering over the elements in the graph.<br>
Processes can be hidden or shown by clicking the process names in top-right corner controls.<br>
You can change the your by clicking on the timeline on the bottom of the graph or by pressing left or right arrow keys.<br>

## Controls

| Action              | Key or button                                       | 
|---------------------|-----------------------------------------------------|
| Go to next year     | Right arrow key or clicking arrow on timeline right | 
| Go to previous year | Left arrow key or clicking arrow on timeline        | 
| Go to first year    | Home key                                            | 
| Go to last year     | End key                                             | 

---
The top left view has controls for the options for the graph:<br>

## Process label
Here you toggle between showing process IDs or process labels (user-defined name)

## Flow label type
Here you can toggle between evaluated flow value or flow type (% or ABS)

## Use transformation stage colors
Here you can toggle between user-defined transformation stage colors or automatically generated colors
> NOTE: Transformation stage colors can be defined in the sheet "Colors" 

## Hide unconnected processes
Here you can toggle between showing or hiding unconnected processes. This option is most useful for debugging purposes

## Freeze node positions
Here you can freeze the node positions in-place.<br>
NOTE: Changing the year causes the nodes to disappear and can be shown again by unfreezing the nodes.

# Reset view
Clicking this resets the view back to default
---

## Sankey graph
[[viz_sankey_graph.png]]

This graph includes data for all the scenarios and allows easy comparison of flow differences.<br>

# Menu: Settings
[[viz_sankey_menu_settings.png]]

# Menu: Tools
[[viz_sankey_menu_tools.png]]

# Menu: Data
[[viz_sankey_menu_data.png]]

# Menu: Scenario
[[viz_sankey_menu_scenario.png]]

Previous part: [[Part 3 Data]]<br>
