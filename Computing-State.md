# Computing State
Productivity State represents the level of productivity in a land uit compared to the historical observation of productivity form that land unit unit over time. The state is determined by comparing the mean annual NPP  of the three most recent years to the distribution of the NPP values for the preceding 13 years.
##  Compute the baseline state using NDVI datasets(2000-2015)
![state flowdiagram](https://raw.githubusercontent.com/LocateIT/MISLAND_GEE/main/Untitled%20Diagram.png)
1. Get the image collection for the baseline period (2000 to 2015)
2. Separate the collection into two i.e the first 12 years (2000-2012) and last 3 years (2013 - 2015)
3. Compute the normal distribution of the NDVI (mean and standard deviation) for the first 12years. For the remaining three years
compute the mean only.
5. Compute the z statistics by subtracting the mean of the first 12 years from the mean of the last three years, divided by the standard deviation from the first 12 years divided by squareroot of 3.
6. Classify the z scores using the thresholds described below

<a href="url"><img src="https://raw.githubusercontent.com/LocateIT/MISLAND_GEE/main/classification.png" height='150' width='700'></a>

## Compute the state for the reporting period
The productivity for the reporting period is calculated similar to the productivity in the baseline period from the 16 most recent years of annual NDVI data up to and including the most recent year include in the reporting period.
