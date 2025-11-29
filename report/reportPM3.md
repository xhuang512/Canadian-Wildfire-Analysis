# Project Milestone 3 - The Vizzionaries Report

## Important Note
- After the submission of our PM2, our repository was accidentally wiped from the Github Classroom. As a result, we were not able to receive detailed feedback until around a week later (as it took the TA's some time to grade ours). We were able to get feedback from Dr. K (thank you for staying late during Lab), but this posed some challenges when making improvements for PM3. We have incorporated the feedback she mentioned to us, but were unable to get the full detailed breakdown rubric in time for us to implement some of these changes.
- Additionally, since our repository was deleted, we have been manually making edits to this file as opposed to making pull requests from the Github repository. We are awaiting a response in regards to our repository and will try to make the necessary changes by the due date.
- (UPDATE ON Nov,28) After consulting with the teaching team, we were instructed to create a new repository and continue the project from there. Fortunately, a local backup preserved most of our latest work. It took some time to figure out the new setup, but we were able to restore the project and continue moving forward.

## Members:
- Blake Taylor 51738490
- Daphne Tian 78295474
- Chriscenci Susanto 17538422
- Xinghao Huang 81848509


## Overview (<500 words) Audience, Dataset, General takeaways


### Dataset Description
The Canadian National Fire Database (CNFDB) is a comprehensive collection of forest fire locations and perimeters compiled from Canadian fire management agencies across provinces, territories, and Parks Canada. The database is standardized into a common format for Canada-wide analysis, though it contains only fires that agencies have chosen to report and map. The original dataset includes forest fire records from 1930–2023. Our analysis focuses on a sampled subset with observations between 1940 and 2023.

### Intended Audience
Our intended audience is the general Canadian public. These are people who are curious about wildfires in their country or even concerned citizens wanting to understand fire patterns in their region. We expect this project will help Canadians visualize and understand where and when major wildfires have occurred across the country, turning complex national fire data into meaningful and interpretable plots. By presenting this information in an engaging, interactive format, we aim to increase public awareness of Canada’s fire history and patterns. This understanding is particularly relevant given increased public attention to wildfire seasons and their impact on communities, air quality, and ecosystems.

### General Takaways
(TO BE CONTINUED)

| **Attribute Name** | **Attribute Type** | **Data Semantics** | **Cardinality** |
|--------------------|--------------------|--------------------|-----------------|
| **NFDBFIREID** | Nominal | Constructed ID combining province-year-fire_id | 436,564 |
| **SRC_AGENCY** | Nominal | Province/Territory/parks code | 13 (BC, AB, SK, MB, ON, QC, NS, NB, NL, YT, NT, PEI, PC) |
| **NAT_PARK** | Nominal | National park identifier (if applicable) | 48 unique values |
| **FIRE_ID** *(Recurring fire?)* | Ordinal | Constructed ID of year-fire_id. Fire identifier | 329,627 unique values |
| **FIRENAME** | Nominal | Name or location description of fire (if applicable) | 28,913 unique values |
| **YEAR** | Quantitative / Temporal | Calendar year of fire occurrence | 80 unique years [1950–2024] |
| **MONTH** | Quantitative | Month of fire occurrence | 12 [1–12] |
| **DAY** | Quantitative | Day of fire occurrence | ~31 [1–31] |
| **LATITUDE** | Quantitative | Geographic coordinate (North–South) | Continuous [-16.03 – 90.00] |
| **LONGITUDE** | Quantitative | Geographic coordinate (East–West) | Continuous [-180.00 – 180.00] |
| **SIZE_HA** | Quantitative | Fire size in hectares | [0.001–44.5+] |
| **CAUSE** | Nominal | Specific fire cause category <br> 5 unique values [H, H-PB, N, RE, U] <br> H = Human <br> H-PB = Human Prescribed Burn <br> N = Natural <br> RE = Reignition <br> U = Undetermined |  |
| **FIRE_TYPE** | Ordinal / Nominal | Type of fire event (different from severity; if includes severity, then ordinal) <br> 27 unique values [Fire, IFR, PB, 4, 5, Grass, Forest, Other, Wildfire, Mutual Aid, Dump, 99, Type 3, Type 5, Type 4, Type 1, Type 2, Ground, Surface, Crown, Req For Assist, Request for Assist, 1, 2, 3, Prescribed Burn, OFR] |  |
| **RESPONSE** | Nominal / Ordinal? | Response type to fire (might be ordinal as response can escalate in priority) <br> 10 unique values [FUL, MON, MOD, MNP, MDP, No Action, Actioned, Limited Action, SUP, PRO] <br> (Could split into another ordinal column) |  |
| **PROTZONE** | Nominal | Protection zone classification | 37 unique values |
| **PRESCRIBED** *(Filtered version of FIRE_TYPE)* | Ordinal | Whether fire was a prescribed burn <br> 3 unique values [N/A, No, PB] |  |
| **REP_DATE** | Temporal | Date fire was reported (if applicable) | 18,212 unique values |
| **OUT_DATE** | Temporal | Date fire was declared out | 12,393 unique values |
| **ATTK_DATE** | Temporal | Date fire suppression began | 60 unique values |
<br>

## Blake Taylor - Temporal and Size Analysis of Canadian Wildfire's

### View 1: Canadian Wildfire Frequency and Geographic Distribution Explorer (1950-2023)

#### Questions and Low-Level Tasks
- Analytic Question 1: "How have wildfire frequency and spatial distribution patterns evolved across Canada over the past seven decades?"
- Tasks:
    - Characterize Distribution (Temporal): How does fire frequency distribute across years from 1950 to 2023?
    - Characterize Distribution (Seasonal): How does fire count vary across months of the year?
    - Characterize Distribution (Spatial): How are fires geographically distributed across Canadian provinces and territories from 1950 to 2023?
    - Compare: How does fire frequency in different decades compare to each other?
    - Filter: Isolate fires from specific time periods (decades or subset of years) or months to examine subset patterns
    - Correlate: How does the temporal pattern (year/month) correlate with geographic distribution?
    - Find Anomalies: Identify years or months with unusually high or low fire counts
    - Derive (Fire Size by Location): Observe the relationship between fire location and fire size.

The line chart effectively shows temporal trends and anomalies over 70+ years. The bar chart reveals seasonal patterns and supports comparison across months. The map of Canada enables spatial pattern recognition. Coordinated filtering across all three views supports complex multi-attribute exploration. Interactive selections allow users to drill down from overview to specific subsets of the data.

#### The Actual Visualization
![Dashboard 1 Demo](../images/Blake%20Taylor%20Dashboard%20Gif/Dashboard1BT.gif)

*Note: The gif is 53 seconds in total*


#### View Description
- The dashboard consists of three coordinated visualizations arranged in a left panel (stacked vertically) and right panel layout.
- Chart 1 - Line Chart (Top Left):
    - Mark: Line with point marks
    - Channels Exploited:
        - Position (X): Year (1950-2023) - quantitative, high precision for temporal comparison
        - Position (Y): Fire count - quantitative, enables magnitude comparison
        - Opacity: Decade selection state (full opacity for selected decade, reduced for others) - effectiveness for highlighting
        - Color: Steelblue (constant) - categorical identity
- Chart 2 - Bar Chart (Bottom Left):
    - Mark: Bar marks
    - Channels Exploited:
        - Position (X): Month (ordinal, 12 categories) - ordered temporal attribute
        - Position (Y): Fire count - quantitative
        - Opacity: Selection state (full for selected month, 0.5 for unselected)
- Chart 3 - Geographic Map (Right):
    - Marks: Geoshape (provinces) + Circle marks (fire locations)
    - Channels Exploited:
        - Position (X, Y): Longitude/Latitude - spatial position
        - Color (points): Fire size (log scale) with orange sequential scheme - quantitative encoding
        - Color (provinces): Light gray background
        - Stroke: Black boundaries between provinces
        - Size: Constant circle size (15px) for visibility
        - Opacity: 0.6 for points to handle overplotting



#### Interaction and Characteristics
- Decade Filter (Dropdown Selection):
    - Type: Point selection with dropdown binding
    - Scope: Global - affects all three views
    - Feedback: Line chart points change opacity, all views filter data
    - Characteristic: High-level filtering for temporal analysis
- Brush Selection (Line Chart):
    - Type: Interval selection on X-axis
    - Scope: Affects bar chart and map (but not line chart itself)
    - Feedback: Immediate visual filtering. Bar heights and map points along with a view in the line chart for what years you are selecting.
    - Characteristic: Direct manipulation for precise temporal range selection
    - Enables: Drill-down from year-level to month-level patterns
- Month Click (Bar Chart):
    - Type: Point selection on categorical axis
    - Scope: Affects line chart and map
    - Feedback:
        - Selected bar gets full opacity (others 0.5)
        - Line chart filters to show only that month's yearly trend
        - Map shows only fires from selected month
    - Characteristic: Bi-directional interaction. Clicking month filters temporal view above it and vice versa.
    - Enables: Cross-view coordination and seasonal analysis
- Interaction Characteristics:
    - Coordinated Multiple Views: All three views are tightly coupled through shared selections
    - Progressive Disclosure: Users can start with overview (all data) and progressively filter to specific subsets
    - Reversibility: All selections can be cleared/changed
    - Immediate Feedback: Visual responses occur instantaneously
    - Cascading Filters: Multiple filters can be active simultaneously (decade AND brush AND month)

#### Important Note for Dashboard 1
- AI models were used to assist in debugging some parts of the plots. Primarily with the map of Canada, as the method for getting the map following the Altair documentation was not working properly (and very low resolution).
- Additionally, assistance was used to implement some of the bi-directional interactivity (bar chart and line graph)
- The far North of Canada was cut off due to there not being any points from that region. Cutting it off allows us to zoom closer into the central provinces/territories where fires are most prominent. 

#### Critique of Dashboard 1
- Strengths:
    1. Effective Multi-Scale Exploration: Supports analysis from decade-level down to specific month-year combinations
    2. Strong Spatial Context: Canadian map with province boundaries significantly improve geographic interpretation
    3. Coordinated Filtering: The interaction design allows complex queries (e.g., "Show July fires in the 1980s across Canada (and even within province)")
    4. Clear Temporal Trends: Line chart effectively shows 70+ years of data without overwhelming the user
    5. Effective Use of Sample Filtering: The sample filter allows for users to take a closer look into trends, without being overwhelmed by ~20,000 points being plotted. The user is able to change the sample size ranging from n = 10,000 to as low as n = 500.
- Weaknesses:
    1. Overplotting on Map: Dense fire regions (BC, Alberta) show significant overplotting where individual points become indistinguishable. We could add a zoom/pan interaction or aggregation view for dense regions.
       - Edit: I was able to solve this by adding a filter for sample size. Users can now choose to sample as low as n = 500 to see a closer inspection of individual points in hotspot regions.
    3. Line Chart: When month is selected, the line chart is quite messy due to some years having high counts of fires while others have low leading to large spikes/dips in the graph. Perhaps another bar chart is better for this type of view.
    4. Limited Province-Level Analysis: While provinces are visible, there's no way to click a province to filter data. We could add a province selection interaction, but when I was testing this it took over 10+ minutes to load. Perhaps there is an easier way to optimize this.
    5. Bar Chart Scale Changes: When brushing, the Y-axis of the bar chart rescales, which can mislead comparisons. Not only that, but some months have extremely low counts (<5) which makes it difficult for users to click on that bar since it is so small in comparison to other months (May-August)
    6. No Clear "Reset" Mechanism: Users must manually clear each selection by clicking outside on the main graph. We could add a "Reset All Filters" button which solves this.
       - Edit: I have been unable to implement this, I believe this is a limitation of Altair.
- Accessibility Issues:
    1. Our colour scheme of oranges and blue may be challenging for colour-blind users. Perhaps we can add an option to change colours for different colour blind types.

### View 2: Wildfire Size Distribution and Lifecycle Timing Analysis

#### Questions and Low-Level Tasks
- Analytic Question 2: "What is the relationship between fire size, seasonal timing, and fire duration patterns?"
- Tasks:
    - Characterize Distribution (Fire Size): How do fire sizes distribute across months? (mean vs median via boxplot statistics)
    - Compare (Seasonal Size Patterns): How does the median fire size compare between summer months vs. other seasons?
    - Identify Outliers: Which fires are extreme outliers in size for their respective months, pushing the mean higher?
    - Characterize Distribution (Temporal - Report/Out Dates): How do fire report dates and extinguishment dates distribute across months?
    - Correlate (Duration): How does the gap between reported and out dates correlate with month/season?
    - Find Anomalies (Year-Month): Which year-month combinations have unusually high fire activity?
    - Filter (Temporal): Examine specific decades or year-month combinations
    - Cluster (Temporal Patterns): Identify clusters of high fire activity in the heatmap
- Suitability: This view is well-suited for these tasks because:
    - Boxplot effectively shows distribution statistics (median, quartiles, median, outliers)
    - Strip plot reveals inner-box fire patterns when toggled
    - Overlaid area chart directly compares two temporal distributions
    - Heatmap excels at revealing year-month clusters and anomalies
    - Log scale handles extreme fire size range (5+ orders of magnitude)
 
#### The Actual Visualization
![Dashboard 2 Demo](../images/Blake%20Taylor%20Dashboard%20Gif/Dashboard2New-BT.gif)

*Note: The gif is 56 seconds in total*


#### View 2 Description
- The dashboard consists of three coordinated visualizations in a 2x1 grid layout (two charts on top, heatmap spanning bottom).
- Chart 1 - Fire Size Distribution (Top Left):
    - Toggle between two views:
        - Boxplot View (Default):
            - Mark: Box-and-whisker composite mark
            - Channels:
                - Position (X): Month (ordinal) - 12 categories
                - Position (Y): Fire size in hectares (log scale) - quantitative
                - Color (Box): Orange - categorical identity
                - Color (Median): Red line - highlights central tendency
                - Color (Outliers): Red dots - alerts to extreme values
                - Length (Box): Interquartile range (25th-75th percentile)
                - Length (Whiskers): 1.5*IQR extent
        - Strip Plot View (Toggle On):
            - Mark: Circle marks (individual fires)
            - Channels Exploited:
                - Position (X): Jittered month position. Adds random offset to prevent overplotting
                - Position (Y): Fire size (log scale) - quantitative
                - Color: Firebrick (red) - categorical identity
                - Opacity: 0.5 - manages overplotting for dense regions
                - Size: 15px constant
- Chart 2 - Fire Lifecycle Timing (Top Right):
    - Mark: Area marks (two overlaid)
    - Channels Exploited:
        - Position (X): Month (ordinal)
        - Position (Y): Count of fires - quantitative
        - Area/Color: Two categories - "Reported" (steelblue) and "Declared Out" (orange)
        - Opacity: 0.4 for both - enables seeing overlap regions
        - Stack: None. Areas overlay rather than stack, making it easier for comparison
- Chart 3 - Fire Activity Heatmap (Bottom):
    - Mark: Rectangle marks
    - Channels Exploited:
        - Position (X): Year (1950-2023) - Ordinal
        - Position (Y): Month (ordinal) - 12 categories
        - Color: Sequential orange scheme - fire count (quantitative)
        - Opacity: Bimodal - full (1.0) for selected cells, very low (0.15) for non-selected

#### Interaction and Characteristics
- Interaction Techniques:
    - Strip Plot View Toggle (Checkbox):
        - Type: Parameter-based view switching
        - Control: Checkbox labeled "Show Individual Fires (Strip Plot)"
        - Mechanism: Uses conditional opacity (0 vs 1) to hide/show layers
        - Feedback: Instant transition between boxplot and strip views, allowing for inner-box inspection.
        - Characteristic: Supports both overview (statistical summary) and detail (individual points) exploration
    - Decade Filter (Dropdown):
        - Type: Point selection with dropdown binding
        - Scope: Global - affects all three charts
        - Feedback: All charts filter to show only selected decade
        - Characteristic: Temporal slicing for decade specific analysis
    - Heatmap Selection (Click):
        - Type: Point selection on two fields (YEAR and MONTH)
        - Toggle: Allows multiple cells to be selected
        - Scope: Affects boxplot/strip plot and area chart
        - Feedback:
            - Selected cells maintain full opacity
            - Non-selected cells fade to 0.15 opacity
            - Top charts filter to show only data from selected year-month combinations
        - Characteristic: Enables precise temporal subset exploration
- Interaction Characteristics:
    - Visual Highlighting: Opacity changes provide clear feedback on selection state
    - Multiple Selection Support: Heatmap allows shift+click for multi-cell selection
    - Coordinated Views: All three charts respond to shared filters

#### Important Note for Dashboard 2
- AI models were used to assist in debugging some parts of the plots. In particular, assistance was used to create the strip plot (incorporating jitter) and axis debugging for the bar + strip plot. 
- After filtering for valid fire sizes (SIZE_HA) the total fire count went from 19835 rows to 18075. This means that 1760 fires were excluded from this analysis.
- Some fires reported / out dates were not collected properly. This is out of our control. I decided to keep ALL the fires in this visulization, despite them not having valid reported / out dates. This is important for the reader to understand before mis-interpreting the "Reported vs. Out" area chart. While it may seem like a lot of fires haven't been successfully put out, it may be due to poor data collection. I believe this is still important to visualize, because it demonstrates the need for proper data collection when dealing with data as important as wildfires.

#### Critique of View
- Strengths:
    - Useful Toggle Design: The boxplot/strip plot toggle supports both statistical overview and detailed inspection within the box.
    - Log Scale Handling: Appropriate use of log scale that handles large outliers of fire size within a clear view.
    - Overlaid Areas: Allows direct visual comparison of "Reported" vs "Out" peaks
        - Users can immediately see that "Out" dates lag "Reported" dates.
    - Heatmap Pattern Recognition: The year-month heatmap reveals:
        - Seasonal consistency (May-August consistently darker)
        - Year-over-year trends, allowing the user to see which years had problematic months.
        - Anomalous events (specific year-month spikes)
    - Use of Opacity: The opacity change (1.0 to 0.15) on heatmap selection provides visual feedback for the user so they know which month/year combo they selected.
- Weaknesses:
    - Limited Interactivity (By Design): Due to JavaScript errors with layered selections, the boxplot/strip plot cannot be clicked for month-based filtering
        - Impact: Users cannot click "July" on the boxplot to filter the heatmap
        - Trade-off Justification: Dr. K advised that I include the option to see within the box as a strip plot, I believe this is important as well because it allows the user to understand the density of points within the quartiles.
        - Potential Solution: Another version could have alternative plots (separate charts rather than layers)
    - Strip Plot Overplotting: Even with jitter and opacity, high-density months (July/August) show severe overplotting
        - Quantification: Large amounts of fires in peak months compressed into ~450px width
        - Suggestion: Add sampling toggle for strip plot view
    - Area Chart Interpretation: As mentioned before, some fires reported / out dates were not collected properly. This is out of our control. I decided to keep ALL the fires in this visulization, despite them not having valid reported / out dates. This is important for the reader to understand before mis-interpreting the "Reported vs. Out" area chart. While it may seem like a lot of fires haven't been successfully put out, it may be due to poor data collection. I believe this is still important to visualize, because it demonstrates the need for proper data collection when dealing with data as important as wildfires.
        - Suggestion: Remove this plot entirely, or only take fires that have valid report vs. out dates.
    - Y-Axis Tick Clarity: Log scale ticks (0.0001, 0.001, 0.01, etc.) may confuse users unfamiliar with log scales
        - Suggestion: Add "small/medium/large" buckets / annotations or reference lines for fire size categories
    - Missing Duration Encoding: While the area chart shows reported vs. out dates, it doesn't directly show fire duration
        - Observation: Duration must be mentally computed from the gap between curves
        - Suggestion: Add a third line/area showing average duration by month
    - Heatmap Size: With 78 years, individual cells are very small.
        - Result: Difficult to click specific cells precisely
        - Suggestion: Increase size of heatmap (which may require a larger screen) or add year range slider.
- Accessibility Limitations:
    - Orange sequential scheme may be problematic for colorblind users
    - Log scale may be barrier for general audience <br>

## Xinghao Huang - Understanding Fire Severity Across Canada

### View 1: Wildfire Event Frequency Over Time by Fire Cause

#### Questions and Low-Level Tasks

- Analytic Question 1 "How do wildfire sizes vary across regions and causes, and how do these patterns change over time"
- Tasks:
    - Characterize Distribution (Fire Event Frequency): How are wildfire events distributed geographically across Canada?
    - Compare (Regional Differences): How does fire activity differ between provinces? 
    - Characterize (Cause Composition): What is the breakdown of fire causes within a selected province? 
    - Compare (Regional Fire Cause Contrast): How does the proportion of different fire causes differ within a province? 
    - Filter (Temporal Exploration): How does the spatial distribution of fire events change over time?
    - Find Anomalies (Spatial-Temporal): Which provinces show unusually high or unusually low fire activity in certain years?
    - Identify Outliers (Cause Frequency): Are there provinces where a single fire cause overwhelmingly dominates compared to others?
    - Cluster (Spatial Patterns): Do clusters of high fire activity appear in certain geographic regions during specific years?

#### The Actual Visualization
![Dashboard 1 Demo](../images/Xinghao%20Huang%20Dashboard%20Gif/Dashboard1XH.gif?v=2)

*Note: The gif is 46 seconds in total*

#### View Description
- This view consists of two coordinated visualizations arranged in a left–right layout:
- Chart 1 – Geographic Map (Left):
    - Mark: Filled geographic shapes (provinces) + point marks (fire events)
    - Channels Exploited:
        - Position (X, Y): Latitude & longitude - quantitative spatial encoding that accurately places fire events geographically.
        - Color (Province fill): Selection state (full highlight for selected province; muted gray for others).
        - Color (Fire points): Fire cause (nominal).
        - Opacity: Used to fade points outside the selected province or year – effective for focus + context.
        - Tooltip (point): Display summary information about year, month, cause, fire size, and agency/province.
- Chart 2 - Fire Cause Frequency Bar Chart (Right):
    - Mark: Bar
    - Channels Exploited:
        - Position (X): Fire cause (nominal).
        - Position (Y): Frequency of fire cause (quantitative).
        - Color: Fire cause (nominal).
        - Tooltip: Display summary ifnormation about cause, frequency, and average fire size.
- Suitability: These choices are well-suited for the intended analytic tasks because:
    - Geographic map captures spatial fire patterns, enabling clear comparison of where events occur across provinces.
    - Point marks encode individual fire events, providing precise geographic placement of each record on the map.
    - The bar chart effectively summarizes cause distributions, allowing comparison of how fire frequency varies between different fire causes.
    - Connection between map and bar chart reinforce cross-view relationships, helping users connect spatial patterns with cause distributions.
    - Opacity adjustments reduce clutter while highlighting relevant marks, ensuring that selected regions and causes remain visually dominant.
    - Tooltips provide additional information, enabling detailed inspection of individual fire events or cause summaries without cluttering the visualization.
 
#### Interaction and Characteristics
- Province Selection (Click):
    - Type: Point selection on categorical geographic units (province polygons).
    - Scope: Affects both the geographic fire-event map and the fire-cause summary bar chart.
    - Feedback:
        - Selected provinces highlight in yellow/gold and others become muted gray.
        - Only fire events from the selected province(s) remain fully visible.
        - The bar chart updates to show cause distribution within the selected province(s).
    - Enables:
        - Linking spatial patterns with cause patterns through coordinated filtering.
        - Intuitive geographic drill-down, letting users focus on a single region without losing the broader spatial 
- Year Slider (Global Temporal Control):
    - Type: Numeric/temporal parameter bound to a slider.
    - Scope: Filters both map points and bar-chart counts.
    - Feedback:
        - Fire points on the map update instantly to reflect the chosen year.
        - The bar chart redisplays cause frequency for that year.
    - Enables:
        - Year-by-year exploration of spatial + causal patterns.
- Show All Years Checkbox (Global Override):
    - Type: Boolean parameter with checkbox binding.
    - Scope: Overrides temporal filtering for all charts.
    - Feedback:
        - When checked, all years are shown simultaneously.
        - When unchecked, charts revert to year-specific filtering.
    - Enables:
        - Quick comparison between overall patterns and specific-year patterns.

#### Critique of View
- Strengths:
    - The geographic map accurately places fire events using latitude–longitude, supporting intuitive regional comparison and clear spatial reasoning.
    - Opacity and province-fill highlighting provide strong visual feedback, making it easy for users to see which region is selected and how the data updates.
    - Fire-cause colors remain fixed across all filters, reducing cognitive load and ensuring consistent interpretation even when categories are absent in a selection.
    - The bar chart effectively aggregates fire-cause frequencies, turning many event-level points into a clear categorical summary for the chosen province and year.
    - Coordinated updates between the map and bar chart reinforce cross-view relationships, helping users connect geographic patterns with cause distributions.
- Weaknesses:
    - High-density regions (e.g., BC, AB) suffer from point overlap, making it harder to perceive local hotspots or clusters of events.
    - Non-selected provinces fade strongly, which may be confused with missing data instead of intentional de-emphasis.
    - Interaction is one-directional, where province clicks update the bar chart, but clicking a cause in the bar chart does not highlight corresponding map points.
    - Year selection only allows one year at a time, limiting exploration of multi-year or decade-level trends.
    - The visualization uses a 20,000-record sample from a ~500,000-record dataset, and the sample may not be fully representative, especially for small provinces or rare fire causes.
## Team Member 3

## Team Member 4


```python

```
