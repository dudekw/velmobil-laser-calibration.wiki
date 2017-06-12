Calibration process:

1. setup environment
    * Put a large object on the any side of the velmobil ( -Y side tested),
    * Lasers need to see two planes,
    * The corner of the object needs to be closer then 2 m from each laser,
    * The corner of the object needs to point in the Y or -Y direction of the velmobil (Y tested),
2. launch laser scanners,
3. save data from ROS topics to files: _laser_front.csv_ and _laser_rear.csv_ (rosbag)
4. launch calibrate_sick_velmobil.m script and set the path to files that contain laser data,
5. choose bounding points of the object corner, first in front laser data, then in rear laser data (first point in the upper left corner of the bounding box, second point in the down right corner of the bounding box),
6. pose of laser are printed in the console. They are given in the front laser frame.
7. values are stored in the _velmobil_laser_poses.yaml_ file also.