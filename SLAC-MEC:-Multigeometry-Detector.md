# Setup the folder
After you have completed the setup of the rietveld environment, setup the files used for this example using:

`milk-examples.py -e 6`

This will copy the files for the SLAC-MEC Multi-geometry detector example as a subfolder in the Detector_Calibrations folder.

# Overview

In this example, we will walk through setting up the calibration process by creating masks and compiling the execution script for a set of 4 detectors placed at irregular positions and angles.

# Detector orientation

For detectors arranged in irregular patterns, such as in this example, the first step would be to rotate the images to match the detector's physical position and orientation:

<img width="400" alt="Combined_rot" src="https://github.com/lanl/MILK/assets/26676287/d3bc54c0-4104-4bc6-b1dd-38b853e96203">

In this example, the rotation of the images has been done already. Compare "quad0_sample.tiff" with the rotated "quad0_sample_ccw_fv.tif" then compare the same for the other 3 detectors. Then we can load the image into pyFAI without specifying mask:

`pyFAI-calib2 quad0_sample_ccw_fv.tif -w 0.82306 -c CeO2 --fix-rot3`

For these detectors, we will set the dimensions at 100 um x 100 um size pixels and 807 x 780 pixels.

Continue to the mask step, we can first automatically mask all the dark spots that have a value of 0 as shown below, then click "Mask between":

<img width="200" alt="mask step 1" src="https://github.com/lanl/MILK/assets/26676287/573f62de-4b07-4e8b-b7a8-4f4aaa970721">

Next, there are many tools available to do this, but I used the polygon selection tool to draw a mask over the triangular area on the left where the detector was blocked or did not detect anything. To use the polygon tool, zoom in on a corner and begin the drawing, then outline the region before completing the shape by clicking on the first corner. It is ok to have some small slits of spots not covered:

<img width="600" alt="mask step 2" src="https://github.com/lanl/MILK/assets/26676287/e57eecfe-2f6e-496f-b75b-f8a9b54b2a88">

Save the mask as "mask1.edf" for potential future uses. Now going to the next part, we see that pyFAI is now showing the image with the masked regions removed. This image is more difficult due to the rings are discontinuous. We have previously used "Extract contiguous peaks" before and now we will also use "Change the ring number" tool to group together the discontinuous parts:

<img width="400" alt="point grouping" src="https://github.com/lanl/MILK/assets/26676287/2c824a0a-da09-48e5-a7e0-937a82e023c8">

The changing ring number tool's selection zone is a rectangle, so it is more convenient to pick the outer-most ring first.Since this image is quite noisy, we will need to select 3 rings for pyFAI to be able to identify the last two. Start with the third one:

<img width="600" alt="third ring selected" src="https://github.com/lanl/MILK/assets/26676287/dbae5c45-1f0b-4bff-90a1-5f72b81fdabb">

Now use the change ring number tool and select all of the points. We will see on the right that the previous partial rings now have 0 peaks, and all the peaks are grouped together in a new "f" part with ring number 6. We will delete the 0 peak rings and change the ring number to 3. Next, repeat the process for ring 2. Ring 1 is continuous as shown so we don't need to do any grouping. You can also click on a ring section repeatedly to add more peaks and increase the density if you would like. Now enter "2" in "Amount of rings to extract", then click "extract more rings", pyFAI would be able to successfully identify the two final rings, and your points should look like this:

<img width="600" alt="5 rings selected" src="https://github.com/lanl/MILK/assets/26676287/ec459404-085c-4a83-a89a-f66d93cd1e93">

Save the points as "points1.npt" for potential future uses. It is always good to check that the azimuthal angles are in the expected range. For this it would be from 90 to 180 degrees and it seems to be correct:

<img width="600" alt="Fitted points" src="https://github.com/lanl/MILK/assets/26676287/3a7a1b7e-ef63-4911-b8fb-c0023f01ab1e">

Now onto the second detector image, "quad1_sample_ccw_fh.tif". Note that each image may be of different number of pixels. For example, detector 2 image has 777 x 805 pixels. The mask for this one is simpler, just mask between 0 and 0 would be sufficient. Grouping the points is harder here since part of ring 2 would be inevitably selected when attempting to group ring 1. We can simply leave ring 1 as multiple parts, but indicate that they are all part of ring 1, and we see that pyFAI is able to identify the third ring:

<img width="600" alt="det2 points" src="https://github.com/lanl/MILK/assets/26676287/e47966e9-633d-466e-bc0b-e8e6dd20b3d3">

Save the result as "det2.poni". Now we move onto the third detector, "quad2_sample_ccw_fh.tif". This image is more noisy than the previous 2. The detector dimension and mask steps are similar, but we need to take great care in identifying the first few rings on the peak picking step, otherwise pyFAI would have difficulty extracting the remaining rings.

For first ring, click 2 - 3 times on each of the sections to put lots of peaks on the ring, group them into 1 ring:

<img width="600" alt="first ring" src="https://github.com/lanl/MILK/assets/26676287/6278243b-0abc-4efd-95e3-9db36aa26006">

Then zoom-in and use the removal tool to delete peaks that are not on the ring:

<img width="600" alt="first ring remove peaks" src="https://github.com/lanl/MILK/assets/26676287/6c8956bb-76a0-4c88-a058-0ee9e2de1b00">

Take your time and repeat this for the next 3 rings, remember you don't have to group them if not possible, just make sure the parts of the same ring get the same number. With 4 dense rings identified, pyFAI should be able to extract the remaining rings, including the second to last ring that is so faint that it is hard to see with our own eyes. The fitted result is shown below:

<img width="600" alt="det3 done" src="https://github.com/lanl/MILK/assets/26676287/eff1e125-2b9f-4a6c-b9aa-253b13cb0c1b">

Save the mask, points, and poni files as mask3.edf, points3.npt, and det3.poni.

