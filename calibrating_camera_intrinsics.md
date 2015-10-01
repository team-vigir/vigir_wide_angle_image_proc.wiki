# Sa camera intrinsics calibration

##  Record Data

Record bagfile of images, possible reduce camera framerate using dynamic_reconfigure before doing so.
```
rosbag record /sa/left/image_raw /sa/left/camera_info
```

## Data Conversion

We have to extract image files from the bagfile, as only those can be read by the Ocamlib calibration toolbox.
* Start roscore and afterwards the image writer node:
```
rosrun image_view extract_images image:=/sa/left/image_raw _filename_format:=left_sa_cam_calib%04i.png
```
* Play back bagfile

Images are saved to the current working directory.

## Image Selection

* Select good images. A good approach is using Ubuntu´s ImageViewer. It allows dragging and dropping the currently viewed image into a folder. Make sure the checkerboard pattern covers all image areas with the images you select. At the same time, try not to bias your selection towards certain image areas. It appears 10+ images are sufficient for good results.
* Convert images to the .pgm format (if you did not generate .pgm) using this script:
```
for img in *.png; do
    filename=${img%.*}
    convert "$filename.png" "$filename.pgm"
done
```
* Go to selected image folder, rename them so they are continuously counting up (needed for calibration to work properly):
```
find . -name '*.pgm' | gawk 'BEGIN{ a=1 }{ printf "mv \"%s\" %04d.pgm\n", $0, a++ }' | bash
```

## Calibration

* Copy images to the OCamlib workspace
* Calibrate using Matlab as described in the [ocamlib tutorial](https://sites.google.com/site/scarabotix/ocamcalib-toolbox)
* Default checkerboard size is  25.25mm
* Number of checkers is 7/5
* Run Calibration once
* Iterate between the following till the average error does not improve anymore
 * Find Center
 * Improve Calibration
 * Reproject Corners