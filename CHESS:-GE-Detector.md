The pyFAI package has a 
`pyFAI-average -h`
'''usage: pyFAI-average [options] [options] -o output.edf file1.edf file2.edf ...

This tool can be used to average out a set of dark current images using mean or median filter (along the image
stack). One can also reject outliers be specifying a cutoff (remove cosmic rays / zingers from dark)

positional arguments:
  FILE                  Files to be processed

optional arguments:
  -h, --help            show this help message and exit
  -V, --version         show program's version number and exit
  -o OUTPUT, --output OUTPUT
                        Output/ destination of average image
  -m METHOD, --method METHOD
                        Method used for averaging, can be 'mean' (default) or 'min', 'max', 'median', 'sum',
                        'quantiles' , 'cutoff', 'std'. Multiple filters can be defined with ',' separator.
  -c CUTOFF, --cutoff CUTOFF
                        Take the mean of the average +/- cutoff * std_dev.
  -F FORMAT, --format FORMAT
                        Output file/image format (by default EDF)
  -d DARK, --dark DARK  Dark noise to be subtracted
  -f FLAT, --flat FLAT  Flat field correction
  -v, --verbose         switch to verbose/debug mode
  -q QUANTILES, --quantiles QUANTILES
                        average out between two quantiles -q 0.20-0.90
  --monitor-name MONITOR_KEY
                        Name of the monitor in the header of each input files. If defined the contribution of
                        each input file is divided by the monitor. If the header does not contain or contains a
                        wrong value, the contribution of the input file is ignored. On EDF files, values from
                        'counter_pos' can accessed by using the expected mnemonic. For example 'counter/bmon'.
  --quiet               Only error messages are printed out

It can also be used to merge many images from the same sample when using a small beam and reduce the spotty-ness
of Debye-Sherrer rings. In this case the "max-filter" is usually recommended.'''
`pyFAI-average CeO2.ge2 -d dark.ge2 -F tif`

Wavelength: 0.1839

# Setup the folder
After you have completed the setup of the rietveld environment, setup the files used for this example using:

`milk-examples.py -e 4`

This will copy the files for the detector calibration and integration example into the current working directory.

The goal of this example is to provide 3 ways of representing Debye-Sherrer ring data via 1D integration, 2D integration, and calibration of detector parameters.

This exercise utilizes the Python Fast Azimuthal Integration (pyFAI) package that is already installed in the rietveld conda environment. From the pyFAI [documentation](https://pyfai.readthedocs.io/en/master/index.html):

"PyFAI uses a 6-parameter geometry definition similar, while not rigorously identical to SPD: One distance, 2 coordinates to define the point of normal incidence and 3 rotations around the main axis; these parameters are saved in text files usually with the .poni extension. In addition, the poni-file may contain the wavelength and the detector definition."

The scripts created for this example will utilize the .poni file and other Maud and detector parameters to perform refinement directly on the Debye-Sherrer ring data and produce fitted diffraction patterns.

# Preparing the calibration files

Inside the folder "calibration_files" contains:
1. A tiff image of the measured rings, "CeO2_126.tif"
2. A mask file, "mask.edf", that provides a mask for pyFAI to identify the valid pixels on the image. The valid pixels corresponds to 0, and is a uniquely generated file corresponding to the specific experiment and instrument. For more details, users are referred to the documentation: [pyFAI mask convention](https://pyfai.readthedocs.io/en/master/conventions.html?highlight=mask#mask), [pyFAI mask generation](https://pyfai.readthedocs.io/en/master/usage/cookbook/calib-gui/index.html?highlight=mask#defining-the-mask)
3. A points file, "points.npt", that contains the set of control point used by pyFAI to calibrate the geometry of a scattering experiment.
4. A provided poni file that we will now provide a walk-through to generate using pyFAI, assuming that we do not have detector information.


With the rietveld conda environment active, navigate to "calibration_files" subfolder and launch pyFAI using:

```
pyFAI-calib2 CeO2_126.tif -w 0.1839 -m mask.edf -n points.npt -c CeO2 --fix-rot3
```

Use the colormap tool <img width="20" alt="colormap" src="https://github.com/lanl/MILK/assets/26676287/2141983d-db1a-4761-8cd2-cba3d5aa8a46"> to adjust the color range to better visualize the rings:

<img width="800" alt="adjust color filter" src="https://github.com/lanl/MILK/assets/26676287/023c34c0-30bf-490b-99be-b413a44e5a12">

Next, enter detector description manually by clicking on the three dots in the detector box -> Manual definition -> enter the pixel and detector sizes -> click "OK":

<img width="800" alt="manual detector description" src="https://github.com/lanl/MILK/assets/26676287/7764a62e-3c75-4772-81f8-b9fb74b202c9">

Click "Next >" onto "Mask". Since a mask is provided in this tutorial, nothing needs to be done here. But you can manually draw the mask using the tools in this section and then save the mask for other datasets from the same detector.

Click "Next >" onto "Peak picking". With the provided points.npt file, we can see that 5 rings are already identified. We do not want to identify partial rings, counting the rings on the image, enter  "12" in "Amount of ring to extract" and "2" in "Number of peaks per degree" then click "Extract more rings", we see the rest of the rings are identified and peaks populated. If you over-count the rings and some partial rings are selected, you can simply delete them by clicking the red X boxes.

<img width="800" alt="extracting peaks" src="https://github.com/lanl/MILK/assets/26676287/f47594cf-c3e8-4f40-8081-a84df85a6ea2">

Save the points data and overwrite points.npt.

When clicking "Next >", pyFAI automatically begins fitting the model to the peaks previously identified. The parameters can be adjusted and re-fit if needed. Then, pyFAI will perform integration in the next section. The top plot shows a 2D visualization of each peak on the rings, and the bottom plot shows the summed results. You can click and drag on the bottom intensity plot to zoom in on the pattern. The vertical lines 

<img width="800" alt="image" src="https://github.com/lanl/MILK/assets/26676287/70aac2b0-11de-45af-9ebb-28f6c153ec76">

Finally, save the results as .poni file, replace the det0.poni in the folder.

# 1D integration