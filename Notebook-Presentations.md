# To Present via Reveal
## Download the latest Reveal
https://github.com/hakimel/reveal.js/releases
Note: Tested with 3.4.1

extract reveal into the folder where the notebook you want to present is located

# Generating slides via nbconvert
Note: might need to install pandoc (This was done after it was already installed)
* If needed install via "conda install pandoc"
This example assumes you're in <repo>/cohort2/exploration
jupyter nbconvert data_exploration_with_sensor_health.ipynb --to nbpresent.exporters.html.PresentExporter --post serve
Note: the slides will now generate using the information explained here.
http://www.damian.oquanta.info/posts/make-your-slides-with-ipython.html


# Example
http://nbviewer.jupyter.org/github/ipython/nbconvert-examples/blob/master/citations/Tutorial.ipynb
* documented command is incorrect on github for nbconvert
** use "jupyter nbconvert --config ipython_nbconvert_config.py"
** need to install pandoc via "conda install pandoc" <- the documentation says this is only needed for development...
