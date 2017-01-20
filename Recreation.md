## Recreation of Cohort 1 Final Notebook Analysis
### Complete

***

#### eigenvector_analysis.py - Bokeh Interactive Viz  
**DATASOURCE**:  
The data for this file is in the following directories.  
dse_capstone/  
dse_capstone/final/data/weekday/  

**OBSERVATIONS**:  This is not a notebook like Dr Freund expected.  Instead its a .py file.  To run the visualization, from the terminal, navigate to the root directory of the git repo and:  
From Terminal: bokeh serve final/eigenvector_analysis.py  
In Browser: http://localhost:5006/eigenvector_analysis

***

#### ExploratoryDataAnalysis_CA2010
**DATASOURCE**:  

These files were then copied to the project git repository and split into the following directories:  
dse_capstone/final/data/total_flow_*  
dse_capstone/final/data/occupancy_*  
dse_capstone/final/data/speed_*  


**OBSERVATIONS**:  
The following are observations about the eigenvectors of Traffic Flow:  
* The first eigenvector represents the negation of the mean vector.  This is because the entire vector is less than zero.  Adding a high coefficient of this vector will decrease the flow vector, eventually to zero.  This vector explains 80% of the variance.
* The second eigenvector represents the difference between morning and evening flows.  A large positive coefficient would mean that traffic is heavier in the morning.  A large negative coefficient would mean that traffic is heavier in the evening.  This vector explain 9% of the variance.
* The third eigenvector represents how much heavier traffic is during rush hours (both morning and evening) than the rest of the time.  A large coefficient of this vector would mean rush hours have much more traffic than regular times.  Its important to note that it affects both morning and evening (nearly equally).  This vector explains 3% of the variance.
* The fourth eigenvector shifts the rush hour to earlier or later in the day.  It has a larger impact on the morning rush hour.  A high positive coefficient here means that rush hour is earlier in the day.  A high negative coefficient means that rush hour is later in the day.  This vector explains 1% of the variance.


***


#### KMeans_GetOptimalClusterCount
**OBSERVATIONS**: An inertia plot is generated after kmeans is executed against the total_flow_transformed.pivot_2009_grouping_weekday_pca_transform_tmp.csv data.

***

#### Reconstruction_NormalizedRootMeanSquareError-5FWY
**DATASOURCE**: The data to regenerate this notebook is located in Cohort1’s S3 bucket in the following directory:  
/dse-team2-2014/output/*.csv  
It looks like this notebook targets information for the I5 freeway.  
These files were then copied to the project git repository and split into the following directories:  
dse_capstone/final/data/5fwy_reconstruction/*  

**OBSERVATIONS**: This notebook ran quickly. Reconstructions are pretty far off.  The error seems high.  **It may be worth it to investigate why the reconstructions are so far of the sample.  

***


#### Traffic_Station_Meta_to_JSON
**REQUIREMENTS**: This notebook requires a geospatial support library, OSGEO's GDAL.
```
conda install gdal
```
Additionally, prior to launching the jupyter notebook, the GDAL data environment variable needs to be configured.  In the following example, GDAL has been installed to the `capstone` environment using Anaconda.  Non-Anaconda environments will have a different path:
```
export GDAL_DATA=/Users/username/anaconda/envs/capstone/share/gdal
```

**DATASOURCES**: This notebook pulls together several data sources and combines them with the PEMS stations.

* s3://dse-team2-2014/dse_traffic/meta 
* [Census shapefiles](https://www.census.gov/geo/reference/ua/urban-rural-2010.html)
([source 1](http://www2.census.gov/geo/tiger/TIGER2010/UA/2010/tl_2010_us_uac10.zip),
[source 2](https://www2.census.gov/geo/tiger/TIGER2010/ZCTA5/2010/tl_2010_06_zcta510.zip))
* [Population density](https://blog.splitwise.com/2014/01/06/free-us-population-density-and-unemployment-rate-by-zip-code/) ([source](https://s3.amazonaws.com/SplitwiseBlogJB/Zipcode-ZCTA-Population-Density-And-Area-Unsorted.csv))

**OBSERVATIONS**: This notebook is used to produce a number of supporting JSON files for use within other notebooks (and/or data analysis steps):
* station_direction.json
* station_meta_density.json
* station_meta_ML.json
* station_meta_ML2.json
* station_meta2.json


***


#### Reconstruction_NormalizedRootMeanSquareError
**DATASOURCE**: The data to regenerate this notebook is located in Cohort1’s S3 bucket in the following directory:  
/dse-team2-2014/output/*.csv  
These files were then copied to the project git repository and split and split into the following directories:  
dse_capstone/final/data/weekday/*  

**OBSERVATIONS**: This notebook ran slower than the above notebook where the eigenvector reconstruction occurs. There are a number of eigenvector charts generated based on the samples data. The notebook serves to detail the top eigenvectors and a reconstruction is performed (with normalized root mean square error) for years between 2008 through 2015. Several of the samples have large variances of means. **It would be interesting to take a deeper look at why these variance are occurring in:  
sample5_total_flow_weekday_2008_NRMSE_0  
sample1_total_flow_weekday_2009_NRMSE_0  
sample6_total_flow_weekday_2009_NRMSE_0  
sample8_total_flow_weekday_2009_NRMSE_0  
sample0_total_flow_weekday_2011_NRMSE_0  
etc.  

In discovering the means, it look like there may be faulty sensors skewing the means.  For this reason, it makes sense to do a reconstruction to eliminate outliers based on sensor health.

***


#### SummaryVis_EigsMeanVar
**DATASOURCE**: The data to regenerate this notebook is located in Cohort1’s S3 bucket in the following directory:  
/dse-team2-2014/output/*.csv  
These files were then copied to the project git repository and split into the following directories:  
dse_capstone/final/data/weekday/*  
dse_capstone/final/data/weekend/*  

**OBSERVATIONS**: A mean vector chart shows the mean traffic flow (vehicles per five minutes) every hour of the day comparing weekend and weekday traffic flows from 2008 to 2015.  
From the percent variance explained, it looks as if the first principal component represents ~83% variance for weekdays and ~90% variance for weekends. Five principal components represent ~95% of both weekend and weekday traffic flows.   

***

#### RegressionAnalysis_Preproccessing

**DATASOURCE**: This notebook requires data that is included in the Git project as well as data that is located in S3.

| Source        | Target           | Comment  |
| ------------- |-------------| -----|
| `S3://dse-team2-2014/output` <ul><li>`total_flow_{year}_mean_vector.pivot_{wtype}_grouping_pca_tmp.csv`</li><li>`total_flow_{year}_eigenvectors.pivot_{wtype}_grouping_pca_tmp.csv`</li></ul> _(where `{year}` is in the form `YYYY` and `{wtype}` is either `weekday` or `weekend`)_ | `./data/weekend/`<br/>`./data/weekday/`<br/> | This data should already be in the target directory the cloned repo (Git project).  If not, it can be retrieved from S3. |
| `station_meta.json` | `./data/regression/` | This data should already be in the target directory the cloned repo (Git project).  If not, it should be generated using the notebook `Traffic_Station_Meta_to_JSON`. |
| `S3://dse-team2-2014/regression` <ul><li>`trim_{year}_wkday.csv`</li><li>`trim_{year}_wkend.csv`</li></ul> _(where `{year}` is in the form `YYYY`)_ | `./data/regression/` | This data _must_ be retrieved from S3; it is **not** part of the repository.  Note that all the regression files are ~`5.7GB`, however you only need the files of the type you will run in the notebook. (eg. `wkend`) |

**OBSERVATIONS**: This notebook can take some time to run (depending on the output desired).  Using only "weekend" data, it took approximately 30 minutes to complete years 2008-2015.  The performs reconstruction of flow coefficients from the `trim` input data, then transforms the following columns into one-hot encoded columns:
`NUM_LANES, FWY_DIR, DISTRICT_ID, FWY_NUM, DAY_OF_WEEK`.
The following files are produced by the notebook (where `{year}` is the year, 2008-2015):
* `preprocessed_{year}_weekend.csv`
* `preprocessed_{year}_weekday.csv`
