# Introduction

This wiki page is devoted to how to install and use the visualization tool

# Download the visualization tool
## Download the repo 
* git clone git@github.com:<username>/DSE_Cohort2_Traffic_Capstone.git
## Go to the visualization tool folder
* cd DSE_Cohort2_Traffic_Capstone/traffic/vis/stations

## Add the associated data

### Create the "data" folder
* mkdir data

### Download the associated year(s) worth of data and unzip it
* https://console.aws.amazon.com/s3/home?region=us-west-2#&bucket=dse-team2-2014&prefix=pivot_output_2015/


## Start a web server in the "root" folder (ie: where the index.html is located)
* python -m SimpleHTTPServer 8889 &

## Lessons Learned about cohort 1 visualization tool
* The code doesn't work in chrome.
** I believe this has to do with the order of the code.  resetForms() is called before it is declared.
