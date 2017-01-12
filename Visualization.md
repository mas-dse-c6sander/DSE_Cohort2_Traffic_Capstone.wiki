# Introduction

This wiki page is devoted to how to install and use the visualization tool

# Download the visualization tool
## Download the repo 
* git clone git@github.com:<username>/DSE_Cohort2_Traffic_Capstone.git
## Go to the visualization tool folder
* cd DSE_Cohort2_Traffic_Capstone/traffic/vis/stations

## Add the associated data
* copy the data to the vis data folder from the final folder

```bash
cd /Users/bohr/workspace/capstone/DSE_Cohort2_Traffic_Capstone/final/data

cp weekend/total_flow_weekend_agg* /Users/bohr/workspace/capstone/DSE_Cohort2_Traffic_Capstone
cp weekday/total_flow_weekday_agg_transformed.pivot_20* /Users/bohr/workspace/capstone/DSE_Cohort2_Traffic_Capstone
cp ./final/data/weekend/total_flow_weekend_eigenvectors.pivot_* /Users/bohr/workspace/capstone/DSE_Cohort2_Traffic_Capstone/traffic/vis/stations/data/
cp ./final/data/weekday/total_flow_weekday_eigenvectors.pivot_* /Users/bohr/workspace/capstone/DSE_Cohort2_Traffic_Capstone/traffic/vis/stations/data/

```

## Start a web server in the "root" folder (ie: where the index.html is located)
* python -m SimpleHTTPServer 8889 &

## Lessons Learned about cohort 1 visualization tool
* The code doesn't work in chrome.
** I believe this has to do with the order of the code.  resetForms() is called before it is declared.
