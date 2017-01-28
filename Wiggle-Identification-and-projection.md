# projectOntoWiggles.py file
This .py file should be used as an import for the traffic functions.
It takes the path for a mean in csv format and the path for the traffic flow in csv format and outputs a dictionary of numpy arrays for the mean vector, a smoothed vector, the difference between the mean and smooth vector (which we refer to as the wiggle magntitude), wiggle coefficient (the projection of data onto the wiggles) and a flattened version of the traffic flow. These can be used for mapping or further exploration.

## projectFlowOntoWiggles(flowdata, mvpath)
### Parameters:
**flowdata** : Path to the flow data in .csv format 
**mvpath** : Path to the mean vector in .csv format
### Returns:
A dictionary of vectors
- **vector.meanVector** is the mean vector stored in a numpy array
- **vector.smoothedVector** is the long, smoothed vector stored in a numpy array
- **vector.diffVector** is the difference between the meanVector and the long, smoothed Vector and reflects the magnitude of the wiggles and is stored in a numpy array. This diffVector is normalized.
- **vector.wiggleCoef** is the projection of data onto the wiggles and is stored in a numpy array
- **b** is a flattened (2d) version of the pivoted traffic/flow data

### Examples
`import projectOntoWiggles as pwg`
`%matplotlib inline`
`import matplotlib.pyplot as plt`

`mvpath = '../final/data/weekday/total_flow_weekday_mean_vector.pivot_2009_grouping_pca_tmp.csv'`
`datapath = '../I15S_data2.csv'`

`output = pwg.projectFlowOntoWiggles(datapath, mvpath)`
`plt.figure(figsize = (40,10))`
`plt.title('Mean vs Smoothed Mean')`
`plt.plot(output['meanVector'])`
`plt.plot(output['smoothedVector'])`
`plt.show()`

