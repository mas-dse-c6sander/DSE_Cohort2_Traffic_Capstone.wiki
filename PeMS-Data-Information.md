# Introduction to PeMS

## Overview
The California Department of Transportation Performance Measurement System (PeMS) that was created to analyze traffic for the state of California.  The system has undergone multiple updates and the PeMS website is now at version 15.1.  The program started in 1999.

## User Guide Tidbits
The following information has been copied from the v5 user manual as a reference.
http://pems.dot.ca.gov/PeMS_Intro_User_Guide_v5.pdf

Interesting Facts
- PeMS started in 1999 as university research project  
- Now deployed statewide across California 
- Over 35,000 detectors report data every 30 seconds 
- Currently has over 12TB of data 
- Data is stored from inception (detector added) and never deleted 

How Does PeMS Work?
PeMS collects data from various types of vehicle detector stations, including inductive  loops, side-fire radar, and 
magnetometers.    To  explain  how  the  data  flow  from  the  field  into  PeMS,  we  will  provide  an  example  using 
inductive loops, the most common type of detection device currently used by Caltrans.  A machine in a cabinet at 
the  side  of  the  road  (a  controller)  records  data  from  loops  installed  at  specific  locations  on  the  freeway.    The machine senses when vehicles travel over the loops by reading the number of times (flow) and for how long the inductance of the loops changes (occupancy).  The controller sends this information to the District TMC via modem every 30 seconds. 

### PeMS Links
* http://pems.dot.ca.gov/?html_x=17&report_form=1&gb=fwy&district_id=3&dnode=search&content=cnt_search&center=39.159822%2C-121.335533&zoom=7&view=p#39.159083,-121.347427,11

### System Calculations
The  automated  detectors  deployed  around  the  state  that  report  data  to  PeMS  measure  the  amount  of  time 
it takes  for  a  vehicle  to  pass  over  them.    This  measure  is  called  occupancy. PeMS  takes  occupancy  and uses  it  to calculate other performance measures, such as speed and delay.
To  calculate  speed,  it  is  necessary  to  know  distance  and  time. PeMS  measures  the  length  of  time  a  detector  is activated when a vehicle passes over it.  To estimate the speed, PeMS needs the length of the vehicle.
  This length must  be  calculated  using  real-world  data  because  detectors  vary  in  tuning  and  each  lane  has a  different composition of traffic.  The result of these calculations is called the g-factor.  PeMS calculates a g-factor for each detector and for each time of day.  With the g-factor and the time measured by the sensor, PeMS calculates the speed and summarizes the estimated speeds over time and space.

### Data Diagnostics and Data Imputation
Reword more data found on pg 10 of the user manual: If PeMS considers detectors to be not providing "good" data or data is missing then it will imputes the data.

The four main imputation methods are:
   - Linear regression from neighbors based on local coefficients
   - Linear regression from neighbors based on global coefficients
   - Temporal medians
   - Cluster medians

This method is used to create a 30-second data set without gaps.  This data is then aggregated into 5 minute increments.

### Detector Health
See Chapter 3 of the user manual.

| **Test Num** | **Det Types** | **Condition** | **Description** | **Diagnostic Test** | **Data Used** | **Diagnostic** |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | ML , HOV, Ramp | Never receive any data samples | PeMS break down this condition into three bins based on the communication infrastructure. The first bin indicates that none of the detectors on the same communication line as the selected detector are reporting data. Note that information about communication lines is not always available. In this case, this test is omitted. | Number of samples received is equal to zero for all detectors on the same communication line. | 30-sec | Line Down |
| 1 | ML , HOV, Ramp | Never receive any data samples |The second bin indicates that none of the detectors attached to the same controller as the selected detector are reporting data. This probably indicates no power at this location or the communication link is broken. | Number of samples received is equal to zero for all detectors attached to the controller. If communication line information is available, then at least one other controller on the same line is reporting data. | 30-sec | Ctlr Down |
| 1 | ML , HOV, Ramp | Never receive any data samples |The third bin indicates that the individual detector is not reporting any data, but other detectors on the same controller are sending samples. This most likely indicates a software configuration error or bad wiring. | Number of samples received is equal to zero, but other detectors on the same controller are reporting data. | 30-sec | No Data |
| 2 | ML , HOV, Ramp | Too few data samples | PeMS received some samples but not enough to perform diagnostic tests. Other detectors reported more samples (so the data feed did not die). | # of samples &lt; 60% of the max collected samples during the test period. | 30-sec | Insufficient Data |
| 3 | ML , HOV, Ramp | Zero occ or flow | There are too many samples with an occupancy (ML only) or flow (RM only) of zero. PeMS suspects that the detector card (in the case of standard loop detectors) is off. | ML: # zero occ samples &gt; % of the max collected samples during the test period. RM: # zero flow samples &gt; % of the max collected samples during the test period. | 30-sec | Card Off |
| 4 | ML , HOV, Ramp | High values | There are too many samples with either occupancy above 0% (ML only) or flow above veh/30-sec (ramps only). The detector is probably stuck on. | ML: # high occ samples &gt; % of the max collected samples during the test period. RM: # high flow samples &gt; % of the max collected samples during the test period. | 30-sec | High Val |
| 5 | ML , HOV | Flow-Occ mismatch | There are too many samples where the flow is zero and the occupancy is non- zero. This could be caused by the detector hanging on. | # flow-occ mismatch samples &gt; % of the max collected samples during the test period. | 30-sec | Interm ittent |
| 6 | ML , HOV | Occupancy is constant | The detector is stuck at some value for some reason. PeMS knows that occupancy should have some variation over the day. PeMS count the number of times that the occupancy value is non-zero and repeated from the last sample (is exactly the same as the last sample). | # repeated occupancyvalues &gt; 5-min samples. | 5-min | Constant |
| 7 | ML , HOV, Ramp | Not enough data samples received | Data feed itself died and PeMS could not collect enough data samples during the day to run the tests. On days where this occurs PeMS mark the detectors that were previously good as good and ones that were previouslybad as _Feed Unstable_. | # of raw data samples collected during the test period received is less than 60% of total expected during test period. | 30-sec | Feed Unstable |

Pg 72 states that we can see on which imputation method was used to create the data.  It might be worthwhile to see if we could download that data.

### Station Level Analysis (Definitions)

#### Traffic Flow (Volume)
In PeMS, traffic flow (volume) is a quantity representing the number of vehicles that passed over each detector on the roadway in a given time period. The units are usually reported in terms of vehicles per time period (i.e. 5-min flow, hourly flow, etc.). Freeways typically have a capacity of approximately 2,000 hourly flow (vehicles per hour) per lane (at one individual detector).

#### Speed

In PeMS, speed is the rate of motion at which a detector records drivers operating their vehicles. For individual detectors (meaning an individual lane) the speed is either measured directly (as is possible with radar detectors) or is calculated using a g-factor accompanying the flow and occupancy (as with single-loop detectors). For the aggregate speed that spans all of the loops, the speed is the flow-weighted mean across the lanes.
The g-factor is a conversion factor used to convert the measured quantities of flow and occupancy into speed for detectors that do not measure speed directly. The g-factor is a combination of two quantities: 1) the average length of the vehicles traveling over the detector and 2) the tuning of the detector. Each detector in the system has its own tuning characteristics. PeMS calculates a g-factor for every single detector over every 5-minute period for an entire week. By doing this, PeMS captures the weekly characteristics of the traffic mix as well as the individual characteristics of each detector.
For more detailed information on speeds and g-factors, go to System Calculations in the Help link.

#### Occupancy (percent time over detector) and Density
In PeMS, occupancy is a quantity that is measured by a detector. It is the percentage of time that a detector is “on” for a given time period (in other words, the percentage of time in which vehicles are passing over the detector). Occupancy is a percentage that ranges from 0 to 100%. The occupancy data is available only at the station level, as it is an individual point measure. Occupancy plots and tables can be pulled in much the same way they are for flow and speed. Users can query occupancy data at any detector station shown in PeMS. At a vehicle detector station (VDS) page in PeMS, occupancy data can be queried by going to Performance pull-down menu and selecting Aggregates and one of the four report options: Time Series, Time of Day, Day of Week, and Quantity Relationships.

#### Vehicle Miles Traveled (VMT), Vehicle Hours Traveled (VHT), and Q (VMT/VHT)
VMT is the total miles driven by all of the vehicles over a freeway segment during a specified time period. When plotted over a spatial segment, this quantity is simply the sum of VMT from the individual detectors. VHT is the total amount of time spent by all of the vehicles over a freeway segment during a specified time period. When plotted over a spatial segment, this quantity is simply the sum of VHT from the individual detectors. Q is the sum of VMT divided by the sum of VHT. For a freeway segment over time it is a measure of the efficiency of the transportation system. It is also the space mean speed (or the harmonic mean of speeds on the freeway).

## Clearing house data
### Meta Data Fields

| **Name** | **Comment** | **Units** |
| --- | --- | --- |
| ID | An integer value that uniquely indenties the Station Metadata. Use this value to &#39;join&#39; other clearinghouse files that contain Station Metadata |   |
| Freeway | Freeway Number |   |
| Freeway Direction | A string indicating the freeway direction. |   |
| County Identifier | The unique number that identifies the county that contains this census station within PeMS. |   |
| City | City |   |
| State Postmile | State Postmile. |   |
| Absolute Postmile | Absolute Postmile. |   |
| Latitude | Latitude. |   |
| Longitude | Longitude. |   |
| Length | Length |   |
| Type | Type. |   |
| Lanes | Total number of lanes. |   |
| Name | Name. |   |
| User IDs[1-4] | User-entered string identifier. |   |

### 5 Minute Data Fields

| **Name** | **Comment** | **Units** |
| --- | --- | --- |
| Timestamp | The date and time of the beginning of the summary interval. For example, a time of 08:00:00 indicates that the aggregate(s) contain measurements collected between 08:00:00 and 08:04:59. Note that second values are always 0 for five-minute aggregations. The format is MM/DD/YYYY HH24:MI:SS. |   |
| Station | Unique station identifier. Use this value to cross-reference with _Metadata_ files. |   |
| District | District # |   |
| Freeway # | Freeway # |   |
| Direction of Travel | N, S, E, W |   |
| Lane Type | A string indicating the type of lane. Possible values (and their meaning are:<br>- [CD (Coll/Dist)](https://ftp.dot.state.tx.us/pub/txdot-info/aus/collector-distributor-fact-sheet.pdf)<br>- CH (Conventional Highway)<br>- FF (Fwy-Fwy connector)<br>- FR (Off Ramp)<br>- HV (HOV)<br>- ML (Mainline)<br>- OR (On Ramp)<br> |   |
| Station Length | Segment length covered by the station in miles/km. |   |
| Samples | Total number of samples received for all lanes. |   |
| % Observed | Percentage of individual lane points at this location that were observed (e.g. not imputed). | % |
| Total Flow | Sum of flows over the 5-minute period across all lanes. Note that the basic 5-minute rollup normalizes flow by the number of good samples received from the controller. | Veh/5-min |
| Avg Occupancy | Average occupancy across all lanes over the 5-minute period expressed as a decimal number between 0 and 1. | % |
| Avg Speed | Flow-weighted average speed over the 5-minute period across all lanes. If flow is 0, mathematical average of 5-minute station speeds. | Mph |
| Lane N Samples | Number of good samples received for lane N. N ranges from 1 to the number of lanes at the location. |   |
| Lane N Flow | Total flow for lane N over the 5-minute period normalized by the number of good samples. | Veh/5-min |
| Lane N Avg Occ | Average occupancy for lane N expressed as a decimal number between 0 and 1. N ranges from 1 to the number of lanes at the location. | % |
| Lane N Avg Speed | Flow-weighted average of lane N speeds. If flow is 0, mathematical average of 5-minute lane speeds. N ranges from 1 to the number of lanes | Mph |
| Lane N Observed | 1 indicates observed data, 0 indicates imputed. |   |

In summary going off of the Observed column let's us know which of the data has been created by the PeMS system vs. what was directly seen by the sensors.  This could be used as a way to determine which sensors are operational or not.

### CHP Incident Data Fields

| **Name** | **Comment** | **Units** |
| --- | --- | --- |
| **CHP Incidents Day file** |
|   | Incident ID | An integer value that uniquely identifies this incident within PeMS. |   |
|   | CC Code | CC Code |   |
|   | Incident Number | an integer incident number |   |
|   | Timestamp | Date and time of the incident with a format of MM/DD/YYYY HH24:MI:SS. For example 9/3/2013 13:58, indicating 9/3/2013 1:58 PM. |   |
|   | Description | A textual description of the incident. |   |
|   | Location | A textual description of the location. |   |
|   | Area | A textual description of the Area. For example, East Sac. |   |
|   | Zoom Map | Zoom Map |   |
|   | TB xy | Lat/lon in state plane. Available from 4/9/2009 |   |
|   | Latitude | Latitude |   |
|   | Longitude | Longitude |   |
|   | District | The District number |   |
|   | County FIPS ID | The FIPS County identifier. |   |
|   | City FIPS ID | The FIPS City identifier. |   |
|   | Freeway Number | Freeway Number |   |
|   | Freeway Direction | A string indicating the freeway direction. |   |
|   | State Postmile | State Postmile |   |
|   | Absolute Postmile | Absolute Postmile |   |
|   | Severity | Severity |   |
|   | Duration | Duration | minutes |
| **CHP Incidents Detail Day File** |
|   | incident\_id | Incident ID |   |
|   | detail\_id | Detail ID |   |
|   | Timestamp | Date and time of the incident with a format of MM/DD/YYYY HH24:MI:SS. For example 9/3/2013 13:58, indicating 9/3/2013 1:58 PM. |   |
|   | description | Description |   |