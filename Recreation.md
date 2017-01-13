## Recreation of Cohort 1 Final Notebook Analysis
### Complete
#### KMeans_GetOptimalClusterCount
Observations: An inertia plot is generated after kmeans is executed against the total_flow_transformed.pivot_2009_grouping_weekday_pca_transform_tmp.csv data.

#### Reconstruction_NormalizedRootMeanSquareError-5FWY
Observations: This notebook ran quickly. Primary run off of these data sets:
./data/{}/total_flow_{}_mean_vector.pivot_{}_grouping_pca_tmp.csv
./data/{}/total_flow_{}_eigenvectors.pivot_{}_grouping_pca_tmp.csv

#### Reconstruction_NormalizedRootMeanSquareError
Observations: This notebook ran slower than the above notebook where the eigenvector reconstruction occurs. Primary run off of these data sets:
./data/{}/total_flow_{}_mean_vector.pivot_{}_grouping_pca_tmp.csv
./data/{}/total_flow_{}_eigenvectors.pivot_{}_grouping_pca_tmp.csv
./data/{}/total_flow_{}_samples.pivot_{}_grouping_pca_tmp.csv

There are a number of eigenvector charts generated based on the samples data.

#### SummaryVis_EigsMeanVar
The data to regenerate this notebook is located in Cohort1’s S3 bucket in the following directory:
/dse-team2-2014/output/*.csv
These files were then copied to the git repository and split into weekday and weekend folders:
dse_capstone/final/data/weekday/*
dse_capstone/final/data/weekend/*

A mean vector chart shows the mean traffic flow (vehicles per five minutes) every hour of the day comparing weekend and weekday traffic flows from 2008 to 2015.
From the percent variance explained, it looks as if the first principal component represents ~83% variance for weekdays and ~90% variance for weekends. Five principal components represent ~95% of both weekend and weekday traffic flows. 


### Outstanding
#### RegressionAnalysis_Preproccessing
This notebook is NOT executable. It requires all files located in https://s3.amazonaws.com/dse-team2-2014/regression/ to be placed in a relative location of ./data/regression