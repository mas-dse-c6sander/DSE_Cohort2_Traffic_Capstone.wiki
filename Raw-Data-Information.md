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

### System Calculations
The  automated  detectors  deployed  around  the  state  that  report  data  to  PeMS  measure  the  amount  of  time 
it takes  for  a  vehicle  to  pass  over  them.    This  measure  is  called  occupancy. PeMS  takes  occupancy  and uses  it  to calculate other performance measures, such as speed and delay.
To  calculate  speed,  it  is  necessary  to  know  distance  and  time. PeMS  measures  the  length  of  time  a  detector  is activated when a vehicle passes over it.  To estimate the speed, PeMS needs the length of the vehicle.
  This length must  be  calculated  using  real-world  data  because  detectors  vary  in  tuning  and  each  lane  has a  different composition of traffic.  The result of these calculations is called the g-factor.  PeMS calculates a g-factor for each detector and for each time of day.  With the g-factor and the time measured by the sensor, PeMS calculates the speed and summarizes the estimated speeds over time and space.

#### Data Diagnostics and Data Imputation
Reword more data found on pg 10 of the user manual: If PeMS considers detectors to be not providing "good" data or data is missing then it will imputes the data.

The four main imputation methods are:
   - Linear regression from neighbors based on local coefficients
   - Linear regression from neighbors based on global coefficients
   - Temporal medians
   - Cluster medians

This method is used to create a 30-second data set without gaps.  This data is then aggregated into 5 minute increments.
## Clearing house data
### 5 minute data
