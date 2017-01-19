# Introduction

This wiki page is devoted to how to install and use the visualization tool

# Download the visualization tool
## Download the tarball given by Conway
* https://console.aws.amazon.com/s3/home?region=us-west-2#&bucket=dse-team1-2015&prefix=additional_cohort1_material/
** capstone_vis.tar.gz
## extract
** tar xzf capstone_vis.tar.gz
## run a simple webserver
* Start a web server in the "root" folder (ie: where the index.html is located)
```
python -m SimpleHTTPServer 8889 &
```
## Launch a browser (firefox works, chrome doesn't)
# http://localhost:8889

## Lessons Learned about cohort 1 visualization tool
* The code doesn't work in chrome.
** I believe this has to do with the order of the code.  resetForms() is called before it is declared.

## Don't use the repo
Although all of the source code is in the repo to run the visualization not all of the code exists to create the needed data files.  Unfortunately this has been lost by Cohort 1.  Cohort 2 will have to decide how to overcome this issue.
* git clone git@github.com:<username>/DSE_Cohort2_Traffic_Capstone.git
### Go to the visualization tool folder
* cd DSE_Cohort2_Traffic_Capstone/traffic/vis/stations


