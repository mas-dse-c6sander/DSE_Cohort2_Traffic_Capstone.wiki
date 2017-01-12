Welcome to the DSE_Cohort2_Traffic_Capstone wiki!

# Project Organization

## Kanban Board
https://kanbanflow.com/board/39b5b82d84b139d7bef8e203f9b72794

## Google Docs:

### DSE260A Team 1 submission for 1 page project proposal
https://docs.google.com/document/d/1uneE6s9WurBlm7KbAEbyrIILXWheAwbuc7BM0M3J7K0/edit

### Ilkay/Yoav proposal
https://docs.google.com/document/d/1MTVnfAPmpZK0k_u4nPz4ZJzD18Xs7syqpCkSht4nUgU/edit#heading=h.udnycnuqolam

### Resource Document
https://docs.google.com/document/d/1F8Inzv1ELa6ctPOCKhs0xIyGPog_4qBHEAXMKAbIQ0g/edit

## Sections
### [Environment Setup](Environment)
### [Visualization Tool](Visualization)

## Recreation of Cohort 1 Analysis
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