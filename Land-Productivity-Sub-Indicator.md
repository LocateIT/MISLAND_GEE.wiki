# 1.0 Land Productivity Updates
This Chapter describes keys steps in the analysis of the default global or national land productivity data, largely derived from EO sources, to measure land productivity degradation for reporting on SDG Indicator 15.3.1.

Productivity is assessed from the annual productivity estimates using three metrics:
1. **Trend**, which measures the trajectory of productivity change over the long term
2. **State**, which compares the current productivity level in a given area to recent historical observations of productivity in that same area, and
3. **Performance**, which indicates the level of local productivity compared with other areas with a similar land productivity potential regionally.

>The extent of land productivity degradation **is first calculated in the baseline period from 2000-2015**, which sets the _**benchmark**_ extent of degradation that forms the _**basis for the comparison**_ of degraded extent in the subsequent _**reporting periods**_

## Updates from version 1 of the GPG
* **Trend** is now assessed over a **_moving window of 16 years_** for both the baseline and reporting periods, rather than 16 years for the baseline and 8 years for the reporting periods as described in Version 1. Trend degradation is now assessed in terms of five z-score levels, which may assist in identifying areas that are potentially degrading or improving, as well as those that are statistically significantly degraded.
* **State** is now calculated using a five-level assessment of z-scores, rather than the decile-change method described in GPG version 1.

## 1.1 Computing Trend/Trajectory
### 1.1.1 Computing trend in the baseline period
Trend is computed at the pixel level using a non-parametric linear regression model. The Mann-kendall Z-score can be used to determine the significance of the slope where the positive Z-scores represent an increase in productivity and negative Z-score represent reducing productivity.
#### Computing steps
1. Get image collection of NDVI for the baseline period (2000 - 2015)
2. Apply linear regression and a non-parametric significance test to the trend of NDVI over time.
3. Classify the results
>> For reporting on SDG Indicator 15.3.1, and for calculating the Land Productivity sub-indicator, classify productivity Trend into one of two classes; degraded or not degraded. Consider only the area of the **lowest negative Z-score level (< -1.96) as degraded**. Areas in **other Z-score classes** should be reported as **not degraded**.

### 1.1.2 Computing Trend for the reporting period
To maintain consistency with the Trend assessment in the baseline, calculate the Trend for the reporting period using a period of 16 years, ending in the last full year of data being reported. For example, reporting in 2021 use NDVI from 2005 to 2020.
 
> Trend slope Z scores for the reporting period should be classified into the three-class map showing areas that are potentially degrading, remaining stable or potentially improving. As with the calculation of productivity Trend in the baseline period.
>>For the purposes of comparing to the baseline when calculating the Land Productivity Sub-Indicator **for SDG indicator 15.3.1**,  only **two classes** are used. The area the area of the lowest negative **Z-score level (< -1.96)** are considered as **degraded**. Areas in **other Z-score classes** should be considered as **not degraded.**

#### selection on MISLAND front-end
The order of selection to compute the trend would be as follows _Selelct SDG 15.3.1/Land Productivity/Producivity indicator'Trend'/Data Source/Reporting Period_ as shown in the diagram.
>Only one selection for the reporting period is done in this case and the returned results should be the trend for the reporting period. The baseline selection is made under the SDG 15.3.1.
 
<a href="url"><img src="https://raw.githubusercontent.com/LocateIT/MISLAND_GEE/main/mislandTrend.png" text-align='center !important' height='390' width='456'></a>

## 1.2 Computing State
Productivity State represents the level of productivity in a land uit compared to the historical observation of productivity form that land unit unit over time. The state is determined by comparing the mean annual NPP  of the three most recent years to the distribution of the NPP values for the preceding 13 years.
###  1.2.0 Compute the baseline state using NDVI datasets(2000-2015)
![state flowdiagram](https://raw.githubusercontent.com/LocateIT/MISLAND_GEE/main/Untitled%20Diagram.png)
1. Get the image collection for the baseline period (2000 to 2015)
2. Separate the collection into two i.e the first 12 years (2000-2012) and last 3 years (2013 - 2015)
3. Compute the normal distribution of the NDVI (mean and standard deviation) for the first 12years. For the remaining three years
compute the mean only.
> Computing mean for the base-line (2000 - 2012)
<a href="url"><img src="https://raw.githubusercontent.com/LocateIT/MISLAND_GEE/main/sdstate.png" height='85' width='148'></a>

> Computing standard deviation (2000 - 2012)
<a href="url"><img src="https://raw.githubusercontent.com/LocateIT/MISLAND_GEE/main/sdbaseline.png" height='116' width='116'></a>

>compute mean (2013 - 2015)
<a href="url"><img src="https://raw.githubusercontent.com/LocateIT/MISLAND_GEE/main/Diagram1.png" height='77' width='150'></a>

>compute z-statistics
<a href="url"><img src="https://raw.githubusercontent.com/LocateIT/MISLAND_GEE/main/Diagram2.png" height='90' width='150'></a>

5. Compute the z statistics by subtracting the mean of the first 12 years from the mean of the last three years, divided by the standard deviation from the first 12 years divided by squareroot of 3.
6. Classify the z scores using the thresholds described below

<a href="url"><img src="https://raw.githubusercontent.com/LocateIT/MISLAND_GEE/main/classification.png" height='150' width='700'></a>

### Compute the state for the reporting period
The productivity for the reporting period is calculated similar to the productivity in the baseline period from the **16 most recent years** of annual NDVI data up to and including the most recent year include in the reporting period.
The mean of the recent 3 years is compared to the distribution of the NDVI values for the preceding 13years, using the method described for calculating the baseline.
>Productivity State degradation can be classified using a three-class map showing areas in which productivity State is degrading (Z = < -1.28), remaining stable (Z = ≥ -1.28 AND ≤ 1.28) or improving (Z = > 1.28). 
>>**For calculating SDG Indicator 15.3.1** requires land to be classified into one of two classes; _degraded or not degraded_. For the purposes of calculating the Land Productivity Sub-Indicator it is recommended that only the area with **the lowest Z score level (z = -1.96) as degraded**. The areas in the other Z-score classes should be considered as not degraded.

#### selection on MISLAND front-end
The order of selection to compute the trend would be as follows _Selelct SDG 15.3.1/Land Productivity/Producivity indicator'State'/Data Source/Reporting Period_ as shown in the diagram. 
>Only one selection for the reporting period is done in this case and the returned results should be the trend for the reporting period. The baseline selection is made under the SDG 15.3.1.

<span align='center'><a href="url"><img src="https://raw.githubusercontent.com/LocateIT/MISLAND_GEE/main/mislandstate.png" text-align='center !important' height='387' width='424'></span>

## Productivity Performance
Productivity Performance indicates the level of local plant productivity relative to other regions with similar productivity potential.





