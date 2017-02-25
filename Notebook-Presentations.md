# Generating slides via nbconvert
* Using nbconvert the notebook will be created with a slide per cell and appears to ignore the slide cell configuration.  Although this provides the most annoying looking slides, at least the slides are consistent and generated quickly.
* Example:
jupyter nbconvert data_exploration_with_sensor_health.ipynb --to nbpresent.exporters.html.PresentExporter --post serve



# nbpresent
The nbpresent 3.0.1 package is included in anaconda2-4.2.0.
https://github.com/Anaconda-Platform/nbpresent

This package is designed to allow for creation of slides within the notebook that get saved with the .ipynb file and therefore would be checked into github and available for all of us to use.  It looks like a theme can be saved.

However, it looks like pdf exporting can have an issue...so perhaps this isn't a good approach.

I didn't find it very intuitive so another solution might be needed...

This approach can be used to generate the slides, however the interactive slide generation tool is extremely slow and buggy.  I do not recommend this approach for our slide generation.  I spent over an hr and couldn't get a few slides to work as expected or even show up in the order that I wanted.