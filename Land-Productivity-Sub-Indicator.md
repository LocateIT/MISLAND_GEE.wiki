# Land Productivity Updates
This Chapter describes keys steps in the analysis of the default global or national land productivity data, largely derived from EO sources, to measure land productivity degradation for reporting on SDG Indicator 15.3.1.

Productivity is assessed from the annual productivity estimates using three metrics:
1. **Trend**, which measures the trajectory of productivity change over the long term
2. **State**, which compares the current productivity level in a given area to recent historical observations of productivity in that same area, and
3. **Performance**, which indicates the level of local productivity compared with other areas with a similar land productivity potential regionally.

>The extent of land productivity degradation **is first calculated in the baseline period from 2000-2015**, which sets the _**benchmark**_ extent of degradation that forms the _**basis for the comparison**_ of degraded extent in the subsequent _**reporting periods**_

## Computational changes from version 1 of the GPG
* **Trend** is now assessed over a **_moving window of 16 years_** for both the baseline and reporting periods, rather than 16 years for the baseline and 8 years for the reporting periods as described in Version 1. Trend degradation is now assessed in terms of five z-score levels, which may assist in identifying areas that are potentially degrading or improving, as well as those that are statistically significantly degraded.
* **State** is now calculated using a five-level assessment of z-scores, rather than the decile-change method described in GPG version 1.

## Computing Trend/Trajectory
Trend is computed at the pixel level using a non-parametric linear regression model. The Mann-kendall Z-score can be used to determine the significance of the slope where the positive Z-scores represent an increase in productivity and negative Z-score represent reducing productivity.

We recommend the use of Z = 1.96 and Z = 1.28 as the boundary between levels as these options balance a reasonably high level of statistical confidence in the assessment of the significance of the Trend slope


### 


