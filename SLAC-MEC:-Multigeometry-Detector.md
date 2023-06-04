# Setup the folder
After you have completed the setup of the rietveld environment, setup the files used for this example using:

`milk-examples -e 6`

This will copy the files for the SLAC-MEC Multi-geometry detector example as a subfolder in the Detector_Calibrations folder. Note that due to the way MILK is installed, scripts inside the MILK/bin folder does not need ".py" in the call to be recognized. But in instances where a local python script is needed, we will see the use of the full command `python script.py`.

# Overview

In this example, we will walk through setting up the calibration process by creating masks and compiling the execution script for a set of 4 detectors placed at irregular positions and angles.

# Detector orientation and setup .poni files

For detectors arranged in irregular patterns, such as in this example, the first step would be to rotate the images to match the detector's physical position and orientation:

<img width="400" alt="Combined_rot" src="https://github.com/lanl/MILK/assets/26676287/d3bc54c0-4104-4bc6-b1dd-38b853e96203">

In this example, the rotation of the images has been done already, see "quad0_sample.tiff" vs the rotated "quad0_sample_ccw_fv.tif" and the same for the other 3 detector images.

We can load the image into pyFAI without specifying mask:

`pyFAI-calib2 quad0_sample_ccw_fv.tif -w 0.82306 -c CeO2 --fix-rot3`

For these detectors, we will set the dimensions at 100 um x 100 um size pixels. The number of pixels vary, for the first one it is 807 x 780. Continue to the mask step, we can first automatically mask all the dark spots that have a value of 0 as shown below, then click "Mask between":

<img width="200" alt="mask step 1" src="https://github.com/lanl/MILK/assets/26676287/573f62de-4b07-4e8b-b7a8-4f4aaa970721">

Next, there are many tools available to do this, but I used the polygon selection tool to draw a mask over the triangular area on the left where the detector was blocked or did not detect anything. To use the polygon tool, zoom in on a corner and begin the drawing, then outline the region before completing the shape by clicking on the first corner. It is ok to have some small slits of spots not covered. If the triangle area is not clear, try changing the colormap ranges, here I am showing the full color range using autoscale:

<img width="600" alt="different color range det0 mask" src="https://github.com/lanl/MILK/assets/26676287/6d41cab5-4dcc-40dc-8625-3e0dc6e70aa4">

Save the mask as "mask0_rot.edf" for potential future uses. If we check the "mask0.edf" already in the folder, we will see that it is a mask for the unrotated image and will be needed later.

Now going to the next part, we see that pyFAI is now showing the image with the masked regions removed. This image is more difficult due to the rings are discontinuous. We have previously used "Extract contiguous peaks" before and now we will also use "multi-select" tool to group together the discontinuous parts:

<img width="400" alt="multi select" src="https://github.com/lanl/MILK/assets/26676287/289744c8-b21d-4d71-8f47-7579278523f1">

The multi-select tool is active when it does not have a check-mark next to the plus-signs. Click the plus-signs to turn on and off the check-mark. In this mode, any peaks you select will be automatically grouped into the same ring number of the ring you selected in the list on the right. To start, with the check-mark on, click any part of the first 3 rings to get the 3 rings partially identified. Then, turn off the check-mark and select ring 1 in the list on the right. Now, any additional peaks you select will be grouped into ring 1.

You can click on a ring section repeatedly to add more peaks and increase the density to ensure that the points cover the ring nicely, but over-clicking may result in excess points scattered around the ring that you can remove with the removal tool. After you fully identified the first 3 rings, extract the remaining 2 rings and your points should look something like this:

<img width="600" alt="det1 points" src="https://github.com/lanl/MILK/assets/26676287/108448d7-e3ea-4fb7-8f53-d78d947ca988">

Save the points as "points0.npt" for potential future uses. It is always good to check that the azimuthal angles are in the expected range. For this it would be from 90 to 180 degrees and it seems to be correct. Save the results as "quad0t.poni".

<img width="600" alt="Fitted points" src="https://github.com/lanl/MILK/assets/26676287/3a7a1b7e-ef63-4911-b8fb-c0023f01ab1e">

The values in your .poni file should be close to the following. If the values are way off, re-inspect the points selected or increase the density of the points:

```
Detector_config: {"pixel1": 9.999999999999999e-05, "pixel2": 9.999999999999999e-05, "max_shape": [807, 780]}
Distance: 0.28185877964514505
Poni1: 0.09562047420077184
Poni2: 0.09754020099503352
Rot1: -0.009152889917150032
Rot2: -0.5725795305306692
Rot3: 0.0
Wavelength: 8.2306e-11
```

Now onto the second detector image, "quad1_sample_ccw_fh.tif". Note that each image may be of different number of pixels. For example, detector 2 image has 777 x 805 pixels. The mask for this one is simpler, just mask between 0 and 0 would be sufficient. Selecting rings 1 and 2 as we did before, and we see that pyFAI is able to identify the third ring:

<img width="600" alt="det2 points correct" src="https://github.com/lanl/MILK/assets/26676287/c7c360ac-5efd-4941-849c-9d9ad01973f7">

It is worth noting that ring 1 is slightly visible at the bottom of the top left quadrant, but be careful to not select it as part of the ring, this will lead to erroneous results:

<img width="600" alt="det2 points" src="https://github.com/lanl/MILK/assets/26676287/97c7d8fa-c035-4a8d-8c34-1534d7b222cd">

Save the result as "quad1.poni". The pyFAI and .poni results are shown below:

<img width="600" alt="det2 integrated" src="https://github.com/lanl/MILK/assets/26676287/461812a0-0730-43c9-b740-8405821e931a">

```
Detector_config: {"pixel1": 9.999999999999999e-05, "pixel2": 9.999999999999999e-05, "max_shape": [777, 805]}
Distance: 0.27505911091126534
Poni1: 0.13308559016925028
Poni2: 0.0038468501983005333
Rot1: -0.015607828112816493
Rot2: -0.5846686409399563
Rot3: 0.0
Wavelength: 8.2306e-11
```

Now we move onto the third detector, "quad2_sample_ccw_fh.tif". This image is more noisy than the previous 2. The detector dimension and mask steps are similar, but we need to take great care in identifying the first few rings on the peak picking step, otherwise pyFAI would have difficulty extracting the remaining rings. For the first few rings, click 2 - 3 times on each of the sections to put lots of peaks on the ring:

<img width="600" alt="first ring" src="https://github.com/lanl/MILK/assets/26676287/0e090748-0299-4c16-8e70-7a768d33d756">

Then zoom-in and use the removal tool to delete peaks that are not on the ring:

<img width="600" alt="first ring remove peaks" src="https://github.com/lanl/MILK/assets/26676287/6c8956bb-76a0-4c88-a058-0ee9e2de1b00">

Take your time on this. With 4 dense rings identified, change the ring numbers to 9, 10, 11, 12 instead of 1, 2, 3, 4. Now pyFAI should be able to extract the remaining rings, including the second to last ring that is so faint that it is hard to see with our own eyes. The fitted result is shown below:

<img width="600" alt="det3 done" src="https://github.com/lanl/MILK/assets/26676287/eff1e125-2b9f-4a6c-b9aa-253b13cb0c1b">

```
Detector_config: {"pixel1": 9.999999999999999e-05, "pixel2": 9.999999999999999e-05, "max_shape": [804, 777]}
Distance: 0.13109347716129607
Poni1: 0.022954995760135096
Poni2: -0.02113538520716056
Rot1: 0.5678980673021831
Rot2: -0.006391094597170942
Rot3: 0.0
Wavelength: 8.2306e-11
```

Save the mask, points, and poni files as mask2_rot.edf, points2.npt, and quad2.poni.

Finally, for the fourth detector, perform the same steps by identifying 4 rings. Start the ring counter at 3, i.e. 3, 4, 5, 6, then extract 9 more rings.

<img width="600" alt="det4 final" src="https://github.com/lanl/MILK/assets/26676287/5c459c1e-214e-41ef-a91f-550ac3f9b517">

```
Detector_config: {"pixel1": 9.999999999999998e-05, "pixel2": 9.999999999999998e-05, "max_shape": [775, 804]}
Distance: 0.10394201738699846
Poni1: 0.027075069505101274
Poni2: 0.07569525219155203
Rot1: -0.44149522620730813
Rot2: 0.006501065524411744
Rot3: 0.0
Wavelength: 8.2306e-11
```

One way to determine the starting ring number is to launch Maud, go to "Phases" tab, select the CeO2 phase, open the "eye" or "shield" looking symbol named "Edit the selected object..." and open "Reflections" list to see the HKL values and estimate the ring number from the d-spacing.

# Integrate and refinement

Next, we will compose the "tutorial.sh" or "tutorial.bat" for this example. Simply copy the tutorial, 1d_azimint.json, and 2d_azimint.json files from a previous example and then replace the relevant input arguments. We will provide the unrotated image files. The 1d integrate script call should look like the following:

```bash
milk-integrate.py \
    "calibration/quad0_sample.tiff" "calibration/quad1_sample.tiff" "calibration/quad2_sample.tiff" "calibration/quad3_sample.tiff" \
    -j "1d.azimint.json" \
    -o "result" \
    -w \
    -p 2 \
    -f "esg" \
    -hp
```

Now modify the above for a 2d integration script call. The unrotated image files are matched in the .json file where we specify the rotations to be done on the image within Maud. Additionally, we also need to update the locations of the image files, mask files, and the radial azimuth range for this set of data. For this set of data, we also need to set "do_solid_angle" to "true" and "opencl_device" to "". Remember to do the same for both the 1d and 2d json files. The "..." indicates lines that are between and not shown here:

```json
    "poni_file": ["calibration/quad0.poni","calibration/quad1.poni","calibration/quad2.poni","calibration/quad3.poni"],
...
    "mask_file": ["calibration/mask0.edf","calibration/mask1.edf","calibration/mask2.edf","calibration/mask3.edf"],
...
    "data_ops": ["rotccw flipud","rotccw fliplr","rotccw fliplr","rotccw flipud"],
...
    "radial_range": [8,70],
...
    "do_solid_angle": true,
...
    "opencl_device": ""
```

In milk-integrate, the mask is checked before the rotation. For a new dataset without the unrotated mask files, we can simply create them by loading the unrotated image into pyFAI and save the masks that way. The unrotated masks are included in this example, but feel free to create them on your own as exercise.

Next, add the esg-loader call for detector calibration, 2D, and 1D integrations. The maud-detector names should match the names that appear when the .par file is loaded into Maud. Everything else is just matching the file names. The detector calibration and 2D esg-loader calls are shown below, add the 1D call as exercise:

```bash
milk-esg-loader.py \
    --interface command \
    --maud-input-par "templates/detector_ang_cal.par" \
    --maud-detectors "det1" "det2" "det3" "det4" \
    --esg-files "result/quad0_sample_det0_2d.esg" "result/quad0_sample_det1_2d.esg" "result/quad0_sample_det2_2d.esg" "result/quad0_sample_det3_2d.esg" \
    --poni-files "calibration/quad0.poni" "calibration/quad1.poni" "calibration/quad2.poni" "calibration/quad3.poni" \
    --maud-output-par "Detector_ang_cal_2d.par" \
    --maud-run-import

milk-esg-loader.py \
    --interface command \
    --maud-input-par "templates/no_ang_cal.par" \
    --maud-detectors "det1" \
    --esg-files "result/quad0_sample_2d.esg" \
    --maud-output-par "No_ang_cal_2d.par" \
    --maud-run-import
```

Finally, call the refinement procedure, and copy the cleanup section:

```bash
echo "starting  MAUD calibration refinements" 
echo "for No_ang_cal_1d.par"
python refine_no_ang_cal.py "No_ang_cal_1d.par"
echo "for No_ang_cal_2d.par"
python refine_no_ang_cal.py "No_ang_cal_2d.par"
echo "for Detector_ang_cal_2d.par"
python refine_detector_ang_cal.py "Detector_ang_cal_2d.par"

## Cleanup a little
echo "Cleaning up"
rm *.lst 
rm *.log
rm *.err
rm *.ins
rm results.txt
```

# Results

Running the script generates the following:

Detector 1 fit:
<img width="600" alt="SLAC-MEC det1 fit" src="https://github.com/lanl/MILK/assets/26676287/c02a0ab2-f7ce-4e49-96e2-f500a63a72a5">

Detector 1 colormap:
<img width="400" alt="SLAC-MEC det1 map" src="https://github.com/lanl/MILK/assets/26676287/365e8067-fc59-4e72-8f78-33373c9d30c9">

Detector 2 fit:
<img width="600" alt="SLAC-MEC det2 fit" src="https://github.com/lanl/MILK/assets/26676287/18378f77-c5be-4f31-a3ed-34c19f8f8a28">

Detector 2 colormap:
<img width="400" alt="SLAC-MEC det2 map" src="https://github.com/lanl/MILK/assets/26676287/b7ec3be5-07e2-48d6-bfb1-f409d3bef158">

Detector 3 fit:
<img width="600" alt="SLAC-MEC det3 fit" src="https://github.com/lanl/MILK/assets/26676287/601612d9-8c7b-45cf-b14a-72197428da10">

Detector 3 colormap:
<img width="400" alt="SLAC-MEC det3 map" src="https://github.com/lanl/MILK/assets/26676287/702db420-208b-4007-99c7-3d03e2eec3fa">

Detector 4 fit:
<img width="600" alt="SLAC-MEC det4 fit" src="https://github.com/lanl/MILK/assets/26676287/72c2029d-eef5-41f5-b862-ab4d93d9ba44">

Detector 4 colormap:
<img width="400" alt="SLAC-MEC det4 map" src="https://github.com/lanl/MILK/assets/26676287/1003b869-cf68-4bb4-8c6c-55952ab9bc3c">

# Closing remarks

Detector 1 required a different fitting strategy than the previous examples, such as the APS example. You can compare the refine_detector_ang_cal.py file to learn more. This is partly due to the use of an arbitrary texture, and the lack of peaks causing the refinement to run-away sometimes. In general, we can see from the colormaps that the patterns are fit rather well.

Individual detectors can be calibrated separately if other detectors fit well except for that one.