# Setup the folder
After you have completed the setup of the rietveld environment, setup the files used for this example using:

`milk-examples.py -e 6`

This will copy the files for the SLAC-MEC Multi-geometry detector example as a subfolder in the Detector_Calibrations folder.

# Overview

In this example, we will walk through setting up the calibration process by creating masks and compiling the execution script for a set of 4 detectors placed at irregular positions and angles.

# Detector orientation and setup .poni files

For detectors arranged in irregular patterns, such as in this example, the first step would be to rotate the images to match the detector's physical position and orientation:

<img width="400" alt="Combined_rot" src="https://github.com/lanl/MILK/assets/26676287/d3bc54c0-4104-4bc6-b1dd-38b853e96203">

In this example, the rotation of the images has been done already. Compare "quad0_sample.tiff" with the rotated "quad0_sample_ccw_fv.tif" then compare the same for the other 3 detectors. Then we can load the image into pyFAI without specifying mask:

`pyFAI-calib2 quad0_sample_ccw_fv.tif -w 0.82306 -c CeO2 --fix-rot3`

For these detectors, we will set the dimensions at 100 um x 100 um size pixels. The number of pixels vary, for the first one it is 807 x 780. Continue to the mask step, we can first automatically mask all the dark spots that have a value of 0 as shown below, then click "Mask between":

<img width="200" alt="mask step 1" src="https://github.com/lanl/MILK/assets/26676287/573f62de-4b07-4e8b-b7a8-4f4aaa970721">

Next, there are many tools available to do this, but I used the polygon selection tool to draw a mask over the triangular area on the left where the detector was blocked or did not detect anything. To use the polygon tool, zoom in on a corner and begin the drawing, then outline the region before completing the shape by clicking on the first corner. It is ok to have some small slits of spots not covered:

<img width="600" alt="mask step 2" src="https://github.com/lanl/MILK/assets/26676287/e57eecfe-2f6e-496f-b75b-f8a9b54b2a88">

Save the mask as "mask0_rot.edf" for potential future uses. If we check the "mask0.edf" already in the folder, we will see that it is a mask for the unrotated image. That will be needed later.

Now going to the next part, we see that pyFAI is now showing the image with the masked regions removed. This image is more difficult due to the rings are discontinuous. We have previously used "Extract contiguous peaks" before and now we will also use "multi-select" tool to group together the discontinuous parts:

<img width="400" alt="multi select" src="https://github.com/lanl/MILK/assets/26676287/289744c8-b21d-4d71-8f47-7579278523f1">

The multi-select tool is active when it does not have a check-mark next to the plus-signs. In this mode, any peaks you select will be automatically grouped into the same ring number. To advance the ring number, click the plus-signs so the check-mark shows up, select any peak, undo the peak selection, click the plus-signs again to remove the check-mark, and now you can continue multi-select peaks with the same ring number. If your pyFAI actually displays an adjustable value between the plus-signs (as the pyFAI documentation seems to indicate), then that's even more intuitive to use!

Since this image is quite noisy, we will need to select 3 rings for pyFAI to be able to identify the last two. Using ring 3 as example of the multi-select:

<img width="600" alt="third ring selected" src="https://github.com/lanl/MILK/assets/26676287/4b588a08-9ab9-4d63-8e7c-b6932e1b7155">

We can just change the ring number from 1 to 3. Next, repeat the process for ring 2. Ring 1 is continuous as shown so we don't need to do anything special. You can click on a ring section repeatedly to add more peaks and increase the density if necessary. Now enter "2" in "Amount of rings to extract", then click "extract more rings", pyFAI would be able to successfully identify the two final rings, and your points should look something like this:

<img width="600" alt="5 rings selected" src="https://github.com/lanl/MILK/assets/26676287/ec459404-085c-4a83-a89a-f66d93cd1e93">

Save the points as "points0.npt" for potential future uses. It is always good to check that the azimuthal angles are in the expected range. For this it would be from 90 to 180 degrees and it seems to be correct. Save the results as "quad0.poni".

<img width="600" alt="Fitted points" src="https://github.com/lanl/MILK/assets/26676287/3a7a1b7e-ef63-4911-b8fb-c0023f01ab1e">

Now onto the second detector image, "quad1_sample_ccw_fh.tif". Note that each image may be of different number of pixels. For example, detector 2 image has 777 x 805 pixels. The mask for this one is simpler, just mask between 0 and 0 would be sufficient. Selecting rings 1 and 2 as we did before, and we see that pyFAI is able to identify the third ring:

<img width="600" alt="det2 points correct" src="https://github.com/lanl/MILK/assets/26676287/c7c360ac-5efd-4941-849c-9d9ad01973f7">

It is worth noting that ring 1 is slightly visible at the bottom of the top left quadrant, but be careful to not select it as part of the ring, this will lead to erroneous results:

<img width="600" alt="det2 points" src="https://github.com/lanl/MILK/assets/26676287/97c7d8fa-c035-4a8d-8c34-1534d7b222cd">

Save the result as "quad1.poni". The pyFAI results are shown below:

<img width="600" alt="det2 integrated" src="https://github.com/lanl/MILK/assets/26676287/461812a0-0730-43c9-b740-8405821e931a">

Now we move onto the third detector, "quad2_sample_ccw_fh.tif". This image is more noisy than the previous 2. The detector dimension and mask steps are similar, but we need to take great care in identifying the first few rings on the peak picking step, otherwise pyFAI would have difficulty extracting the remaining rings. For the first few rings, click 2 - 3 times on each of the sections to put lots of peaks on the ring:

<img width="600" alt="first ring" src="https://github.com/lanl/MILK/assets/26676287/0e090748-0299-4c16-8e70-7a768d33d756">

Then zoom-in and use the removal tool to delete peaks that are not on the ring:

<img width="600" alt="first ring remove peaks" src="https://github.com/lanl/MILK/assets/26676287/6c8956bb-76a0-4c88-a058-0ee9e2de1b00">

Take your time on this. With 4 dense rings identified, change the ring numbers to 9, 10, 11, 12 instead of 1, 2, 3, 4. Now pyFAI should be able to extract the remaining rings, including the second to last ring that is so faint that it is hard to see with our own eyes. The fitted result is shown below:

<img width="600" alt="det3 done" src="https://github.com/lanl/MILK/assets/26676287/eff1e125-2b9f-4a6c-b9aa-253b13cb0c1b">

Save the mask, points, and poni files as mask2_rot.edf, points2.npt, and quad2.poni.

Finally, for the fourth detector, perform the same steps by identifying 4 rings. Start the ring counter at 3, i.e. 3, 4, 5, 6, then extract 9 more rings.

<img width="600" alt="det4 final" src="https://github.com/lanl/MILK/assets/26676287/5c459c1e-214e-41ef-a91f-550ac3f9b517">

One way to determine the starting ring number is to launch Maud with the CeO2 phase, open the "eye" or "shield" looking symbol named "Edit the selected object..." and open "Reflections" list to see the HKL values and estimate the ring number from the d-spacing.

# Integrate and refinement

Next, we will compose the "tutorial.sh" for this example. Simply copy the tutorial.sh from a previous example and then replace the relevant input arguments. We will provide the unrotated image files. The integrate script call should look like:

```bash
milk-integrate.py \
    "calibration/quad0_sample.tiff" "calibration/quad1_sample.tiff" "calibration/quad2_sample.tiff" "calibration/quad3_sample.tiff" \
    -j "detector.azimint.json" \
    -o "result" \
    --overwrite \
    -p 2 \
    -f "esg1" "esg_detector" \
    -hp
```

The unrotated image files are matched in the .json file where we specify the rotations to be done on the image within Maud:

```json
"data_ops": ["rotccw flipud","rotccw fliplr","rotccw fliplr","rotccw flipud"],
```

In milk-integrate, the mask is checked before the rotation. For a new dataset without the unrotated mask files, we can simply create them by loading the unrotated image into pyFAI and save the masks that way. The unrotated masks are included in this example, but feel free to create them on your own as exercise.

Next, add the eg-loader call. The maud-detector names should match the names that appear when the .par file is loaded into Maud. Everything else is just matching the file names.

```bash
milk-esg-loader.py \
    --interface command \
    --maud-input-par "templates/initial_geometry.par" \
    --maud-detectors "det1" "det2" "det3" "det4" \
    --esg-files "quad0_sample_det0_2d.esg" "quad0_sample_det1_2d.esg" "quad0_sample_det2_2d.esg" "quad0_sample_det3_2d.esg" \
    --poni-files "calibration/quad0.poni" "calibration/quad1.poni" "calibration/quad2.poni" "calibration/quad3.poni" \
    --maud-output-par "test_geometry.par" \
    --maud-run-import
```

Finally, call the refinement procedure, and copy the cleanup section:

```bash
echo "starting  MAUD calibration refinements" 
echo "for test_geometry.par"
python refine_detector_ang_cal.py "test_geometry.par"

## Cleanup a little
echo "Cleaning up"
rm *.lst 
rm *.log
rm *.err
rm *.ins
rm results.txt
```

# Closing remarks
