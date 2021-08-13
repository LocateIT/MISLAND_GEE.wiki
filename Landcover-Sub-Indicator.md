# MISLAND Land Cover and Land cover Change Assessment
MISLAND will provide users the opportunity to view the land cover data, compute land cover changes between years but also compute land cover changes in comparison to the baseline year 2015 as recommended in the GPG. The methodological workflow is as summarized in this section.

> **Note:** The improvements from version 1 of the GPG include:
> 1. Clear guidelines on establishing the baseline period(2000 - 2015) and the comparison to the reporting periods
> 2. A detailed definition of the transition matrix to define the type of degradation and the type of improvements in a given area.
> 3. Guidelines on using other datasets particularly the CGLS-LC100 (2015 - 2019) which may not be consistent with the CCI_LC archive.

## Establishing the Baseline
In order to track changes in the extent of degraded land for the purposes of assessing SDG Indicator 15.3.1 it is necessary to calculate the baseline.

### To set the baseline for computing Land-cover sub-indicator
1. Select two dates of land cover to compare within the baseline period (2000 - 2015): The selection should be 2015 and 2000.
> **Note:**
> The selection can be 2015 and another year between 2000 and 2014. A longer duration (2015 and 2000) may result in a larger extent of degradation, whereas a shorter duration may not capture sufficient land cover change. For consistency with other sub-indicators MISLAND will use the longer duration for the assessment of land cover changes.

2. Use the transition matrix to compare land cover changes between the selected years(2000 and 2015)
![Land cover transition Matrix](https://raw.githubusercontent.com/LocateIT/MISLAND_GEE/main/LC1.png)

3. Classify transitions (degraded, stable and improving) for the baseline period.
> **Note:**
> For assessing indicator 15.3.1 consider only two classes degraded and not degraded. In that case the stable and improving classes are grouped into one class of not degraded.

## Land cover change in the reporting period
The selection of dates for the Land cover change assessment is restricted by the availability of appropriate and consistent datasets suitable for comparison with the 2015 baseline year. The CCI-LC data and CGLS-LC100m can be adopted for this purpose.

### To compute land cover changes for the reporting period 
1. Select two land cover maps, one for the baseline year (2015) and one for the reporting year.
2. Use the transition matrix to compare land cover changes between the baseline year(2015) and selected reporting year.
3. Classify the transitions (degraded, stable and improving).
> **Note:**
> For comparison to the baseline classify into 2 classes (degraded and not degraded. the not degraded is a combination of the stable and improved class.)

