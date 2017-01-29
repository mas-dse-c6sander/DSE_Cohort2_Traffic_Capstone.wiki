There are wiggle-type variances in the traffic data.  We need to understand whether or not the wiggles are an artifact of data collection, or if they are indeed a function of traffic.  These functions are available to help analyze the wiggles by trying to smooth out the mean and then subtracting the wiggles to see the impact of the wiggles.

## aw.smooth(meanDataPath, type, factor)

### Parameters
- ** meanDataPath **: Mean data as a csv file path.
- ** type **: The type of interpolation performed.  Options are akima, linear and cubic
- ** factor **: This is the value to scale the interpolated data to smooth. 

### Return Value
Returns a dictionary of arrays.
- **meanVector** is the mean vector stored in a numpy array
- **smoothedVector** is the long, smoothed vector stored in a numpy array
- **diffVector** is the difference between the meanVector and the long,
smoothed Vector and reflects the magnitude of the wiggles and is stored in a numpy array. This diffVector is normalized.
- **wiggleCoef** is the projection of data onto the wiggles and is stored in a numpy array
- **timelabels** is the index of each time increment (0-288)
- **b** is a flattened (2d) version of the pivoted traffic/flow data


`%matplotlib inline`
`import matplotlib.pyplot as plt`
`import analyzeWiggles as aw`
`import pandas as pd`
`import numpy as np`

`mvpath = '../final/data/weekday/total_flow_weekday_mean_vector.pivot_2009_grouping_pca_tmp.csv'`
`datapath = '../../I15S_data2.csv'`

`vectors = aw.smooth(mvpath, 'cubic', 4)`
`plt.figure(figsize = (40,10))`
`plt.plot(vectors['meanVector'])`
`plt.plot(vectors['timelabels'], vectors['smoothedVector'])`
`plt.show()`

`plt.figure(figsize = (40,10))`
`plt.plot(vectors['timelabels'],vectors['diffVector'], color="blue", linewidth=2)`
`plt.title("Magnitude of wiggles")`
`for i in range(0,288,12):`
    `plt.axvline(x=i, linewidth=.75, color='gray')`
    `plt.axvline(x=i+6, linewidth=.5, color='gray')`
    `plt.axvline(x=i+3, linewidth=.25, color='purple')`
    `plt.axvline(x=i+9, linewidth=.25, color='purple')`
`plt.show()`

## aw.interpolate(meanVector, type, factor)

### Parameters
- ** meanVector **: Mean vector as a numpy array.
- ** type **: The type of interpolation performed.  Options are akima, linear and cubic
- ** factor **: This is the value to scale the interpolated data to smooth. 

### Return Value
Returns a list of two arrays.  The first array is an index (0 through 288) representing the time.  The second array is the values array.

`meanVector = pd.read_csv(mvpath, header=None).values[0]`
`print type(meanVector)`

`plt.figure(figsize = (10,10))`
`plt.plot(meanVector, linewidth=.5)`
`legendItems = ['meanVector']`
`for i in [4,6,8]:`
    `for t in ['linear', 'akima', 'cubic']:`
        `interpolate = aw.interpolate(meanVector, t,i )`
        `plt.plot(interpolate[0], interpolate[1], linewidth=.5)`
        `legendItems.append(t+`i`)`

`plt.legend([a for a in legendItems])`
`plt.show()`