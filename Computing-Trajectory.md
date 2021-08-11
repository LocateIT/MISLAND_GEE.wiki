# Computing Trajectory/Trend
Productivity trend describes the change in productivity over the long term on a pixel level. This calculated by fitting a non-parametric linear regression model for NPP.  The Mann-Kendall 'Z' score calculated  can be used to determine the significance of the trend slope. Positive Z scores represent increased productivity while negative Z scores represent decreasing productivity.
## Computing productivity trend in the baseline period
Productivity in the baseline period is calculated using all 16 annual productivity measurements between 2000-2015.
1. Get the NDVI image collection 2000-2015
2. Perform non-parametric significance test using Mann-Kendal for the entire collection
3. Classify the results using the thresholds below





