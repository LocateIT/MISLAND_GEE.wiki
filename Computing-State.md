# Computing State
To compute the state:
* Compute the baseline state using NDVI datasets(2000-2015)
![state flowdiagram](https://raw.githubusercontent.com/LocateIT/MISLAND_GEE/main/Untitled%20Diagram.png)
1. Get the image collection for the baseline period (2000 to 2015)
2. Separate the collection into two i.e the first 12 years (2000-2012) and last 3 years (2013 - 2015)
3. Compute the normal distribution of the NDVI (mean and standard deviation) for the first 12years. For the remaining three years
compute the mean only.
5. Compute the z statistics by subtracting the mean of the first 12 years from the mean of the last three years, divided by the standard deviation from the first 12 years divided by squareroot of 3.
6. Classify the z scores using the thresholds described below
![classification](https://raw.githubusercontent.com/LocateIT/MISLAND_GEE/main/classification.png =700x300)
