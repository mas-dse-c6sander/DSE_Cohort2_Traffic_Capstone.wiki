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

Data imputed by PeMS _**is**_ aggregated into the 5-minute data files (flow, speed, and occupancy). ([source](http://pems.dot.ca.gov/PeMS_Intro_User_Guide_v5.pdf), pg. 8)

Data imputation methodology derived from

[_"Detecting errors and imputing missing data for single loop surveillance systems"_ 
by Chen, Kwon, Skabardonis and Varaiya (2002, UCBerkley)](http://pems.dot.ca.gov/Papers/loops_asv2.pdf)

### Sensor Failure Detection
In this methodology, sensors are declared good or bad for an entire day based on analysis of the previous day's data for that sensor.  Sensors can be declared bad if they exhibit one or more of the following failure modes:

| Failure mode | Likely reason for failure |
|--------------|-----------------------------|
| Occupancy and flow are mostly zero | Sensor stuck signaling 'off' |
| Non-zero occupancy and zero flow | Sensor 'on' signal hangs  |
| Very high occupancy | Sensor 'on' signal hangs  |
| Constant occupancy and flow | Sensor stuck 'on' or 'off' |

### For d11 2016
* Over the month of Jan 2016, ~5% of the stations always have 0% observed data
* Over the month of Jan 2016, 10% of the stations had less than 50% of observed data
* Over the month of Jan 2016, the total amount of data 100% observed is ~80%. Therefore, only 80% of the stations worked 100% of the time.