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
4. A provided poni file that we will now provide a walk-through to generate using pyFAI.


With the rietveld conda environment active, navigate to "calibration_files" subfolder and launch pyFAI using:

```
pyFAI-calib2 CeO2_126.tif -w 0.1839 -m mask.edf -n points.npt -c CeO2 --fix-rot3
```

Use the colormap tool <img width="20" alt="colormap" src="https://github.com/lanl/MILK/assets/26676287/2141983d-db1a-4761-8cd2-cba3d5aa8a46"> to adjust the color range to better visualize the rings:

<img width="500" alt="adjust color filter" src="https://github.com/lanl/MILK/assets/26676287/023c34c0-30bf-490b-99be-b413a44e5a12">



<img width="400" alt="image" src="https://github.com/lanl/MILK/assets/26676287/cff3f664-0182-4bd7-913c-daaa2f0054c4">




<img width="400" alt="image" src="https://github.com/lanl/MILK/assets/26676287/3747abf3-99f2-48a3-97e7-a3c23f539ac6">



# 1D integration