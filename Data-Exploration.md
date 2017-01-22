#Sections
### [Data exploration for on/off ramps] (Data exploration for ramps)

# Notes about the data

## Data Missing
| Year | Missing Data |   |   |   |
|------|--------------|---|---|---|
| 2016 | 1/13, 1/14 (All Districts)  |   |   |   |
|      |              |   |   |   |
|      |              |   |   |   |

## Years spanned
Also it looks like the PeMS site offers all data from 1999 but starting in 2003 is when there is data showing for each month for the 5min data.  In 1999 it starts in July, but apparently the system was down in August.

## Imputed Data

Data imputed by PeMS is aggregated into the 5-minute data files. ([source](http://pems.dot.ca.gov/PeMS_Intro_User_Guide_v5.pdf), pg. 8)

### For d11 2016
* Over the month of Jan 2016, ~5% of the stations always have 0% observed data
* Over the month of Jan 2016, 10% of the stations had less than 50% of observed data
* Over the month of Jan 2016, the total amount of data 100% observed is ~80%. Therefore, only 80% of the stations worked 100% of the time.