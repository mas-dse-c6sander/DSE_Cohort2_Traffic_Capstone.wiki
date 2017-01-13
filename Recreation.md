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

### Outstanding
#### RegressionAnalysis_Preproccessing
This notebook is NOT executable. It requires all files located in https://s3.amazonaws.com/dse-team2-2014/regression/ to be placed in a relative location of ./data/regression