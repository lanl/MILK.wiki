# Setup the folder
After you have completed the setup of the rietveld environment, setup the files used for this example using:

`milk-examples.py -e 5`

This will copy the files for the APS Multi-geometry Hydra detector example as a subfolder in the Detector_Calibrations folder.

This example is very similar to the previous one, but instead of one detector image, we have 4 detectors:

<img width="600" alt="Combined image" src="https://github.com/lanl/MILK/assets/26676287/9d0da4c4-18a1-4d2c-bc6c-577f44035bfc">

Notice the 4 images are all rotated. We will need to first account for this rotation during the .poni file generation. We will walkthrough the process for detector GE1 and leave the other 3 as exercise.

Open pyFAI with `pyFAI-calib2 ge1.tif -w 0.13051 -m mask1.edf -n ge1_points.npt -c CeO2 --fix-rot3`. This time, the rings are already selected and the points are saved. We see:

<img width="600" alt="GE1 with points" src="https://github.com/lanl/MILK/assets/26676287/731f90e6-1c55-42b7-8352-1aa8df2732e5">

If we fit the data as-is, we see the azimuthal angles are between -90 and -180, as suggested by the orientation of the ge1.tif image:

<img width="600" alt="before rotation" src="https://github.com/lanl/MILK/assets/26676287/88799349-95ce-4960-814c-bb6b7c22c8f2">

Going back to "Geometry Fitting", since we set "Rotation 3" to be fixed, we can adjust it manually:

<img width="600" alt="Adjusting rotation" src="https://github.com/lanl/MILK/assets/26676287/7a263817-7135-42da-a365-4a312ac21631">

We expect the azimuthal angles to be roughly between -30 and -110 degrees. Enter the value of -1.2 then press enter to obtain a new fit and observe the difference:

<img width="600" alt="after rotation" src="https://github.com/lanl/MILK/assets/26676287/fc54b706-a1fb-4eb3-b306-4ec267c7b2e8">

Try a few rotation 3 values on your own to see the effect of the rotation. It does not change the overall fit, but simply shifts the data along the azimuthal axis.

Save the final results as ge1.poni, then repeat the process for the other 3 detectors to get the following. They don't have to match perfectly since the refinement process will take care of the adjustments.

GE2:

<img width="600" alt="after rotation ge2" src="https://github.com/lanl/MILK/assets/26676287/d49e1b0b-751c-4906-976c-899af4b76c60">

GE3:

<img width="600" alt="after rotation ge3" src="https://github.com/lanl/MILK/assets/26676287/68e4a8f3-5168-4036-a01e-7550a22c919f">

GE4:

<img width="600" alt="after rotation ge4" src="https://github.com/lanl/MILK/assets/26676287/c8995b59-ba69-4695-bb96-fcd99b6d561d">