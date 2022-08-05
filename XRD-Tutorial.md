To follow this tutorial you will need to install MILK according to [Installing MILK](https://github.com/lanl/MILK/wiki/Installation).

# Setup the folder 
* Create a working directory to run the analysis in. 
* Download the files to a sub folder (.e.g /working directory/data) 
* In a terminal activate the MILK conda environment and navigate to the working directory.

# The template analysis
MILK can be used to setup an analysis from a refined template created manually in the MAUD GUI or from scratch. The [HIPPO Texture Tutorial](https://github.com/lanl/MILK/wiki/HIPPO-Texture-Tutorial) demonstrates the latter, but the former is often a more time efficient method for one off analyses. A template is provided for this example in which a basic Rietveld is done on a Ti6Al4V diffraction pattern taken at the CHESS synchrotron source. The dataset we'll be analyzing is from a heating cycling in which initially only alpha and steel phases are present. Upon heating the beta phase increases until at the hold temperature no alpha is present. On cooling alpha, beta, and steel phases are present. The pattern containing the three phases at the end of the cycle is chosen for the template and will be the start of the sequential refinement. A sequential refinement often makes sense for temperature histories since the variation is small from sequential diffraction histograms. To shorten the example ~1000 data frames are removed and key phase transitions are included.

The initial refinement setup the detector, instrument calibration, phases, texture model, etc... so MILK will only need to handle swapping data, and performing a sequential refinement in which lattice parameters are copied from one analysis to another. The starting pattern fit is:
<img width="994" alt="image" src="https://user-images.githubusercontent.com/7084261/183079566-30450c7a-7999-4c9b-bfc7-c34372154c0a.png">

