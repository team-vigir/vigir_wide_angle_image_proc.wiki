This repo contains packages related to processing of camera images using the [ocamlib](https://sites.google.com/site/scarabotix/ocamcalib-toolbox) toolbox as a back-end.

The packages are:
* [vigir_ocamlib_tools](https://github.com/team-vigir/vigir_wide_angle_image_proc/tree/master/vigir_ocamlib_tools) provides ocamlib based functionality in a single package.
* [vigir_wide_angle_image_proc](https://github.com/team-vigir/vigir_wide_angle_image_proc/tree/master/vigir_wide_angle_image_proc) provides a ROS nodelet that allows selectively rectifying fisheye images and creating a virtual pinhole camera. The node supports tracking arbitrary tf frames. For instance, a "virtual pinhole camera" that follows a robot's endeffector can be created.

See [[calibrating camera intrinsics|calibrating_camera_intrinsics]] for info on how to calibrate a camera (based on a Atlas robot example).

The below images show a example of use on the BDI Atlas robot.

Original fisheye image:

![](https://github.com/team-vigir/vigir_wide_angle_image_proc/wiki/images/fisheye.png)


Rectified simulated pinhole camera image looking down at the hand:

![](https://github.com/team-vigir/vigir_wide_angle_image_proc/wiki/images/fisheye_rect.png)