Welcome to the robot_sensors wiki!
* `rosdep install --from-paths src --ignore-src`


# udev
## usb port command
* `lsusb`
* `ls /dev/ttyUSB*`
* `ls -l /dev |grep ttyUSB`
* `ls /dev/ttyACM*`
* `ls -l /dev|grep ttyACM`
* `sudo chmod a+rw /dev/ttyACM0`
* `sudo chmod a+rw /dev/input/js0`


## usb device udev install
* `roscd robot_sensors/rules`
* `sudo chmod +x initenv.sh`
* `sudo sh initenv.sh`


# Launch
## tf
* `roslaunch robot_sensors midtank_tf.launch.xml`
## imu
* Publisher and 3D visualization:
> `roslaunch robot_sensors razor-pub-and-display.launch razor_SEN:=10736`
* Publisher only:
> `roslaunch robot_sensors razor-pub.launch`
* Publisher only with diagnostics:
> `roslaunch robot_sensors razor-pub-diags.launch`
* 3D visualization only:
> `roslaunch robot_sensors razor-display.launch`
* `roslaunch robot_sensors my_razor-pub.launch razor_SEN:=10736`
## px4
* `sudo apt-get install ros-indigo-mavros`
* `sudo apt-get install ros-kinetic-mavros`
* `roslaunch robot_sensors px4.launch `
* `roslaunch robot_sensors my_px4.launch `

## ydlidar
* `roslaunch robot_sensors lidar_view.launch`
* `roslaunch robot_sensors lidar.launch`
## ZED
* // A) With zed odometry:
* `roslaunch robot_sensors my_ZED_cam.launch publish_tf:=true`
* // B) With rtabmap odometry:
* `roslaunch robot_sensors my_ZED_cam.launch publish_tf:=false`


## base_link
* `roslaunch robot_sensors my_bigTank_arduino_tf.launch`
* `roslaunch robot_sensors my_midTank_arduino_tf.launch`
* `roslaunch robot_sensors my_midTank_arduino_NO_tf.launch`

* `roslaunch robot_sensors keyboard_teleop.launch`

## rtabmap
* `roslaunch robot_sensors my_rtabmap.launch rtabmap_approx_sync:=false`     (exact sync)
* use lidar scan
* `roslaunch robot_sensors my_rtabmap.launch rtabmap_approx_sync:=true subscribe_scan:=true Grid_FromDepth:=false`      (approx sync)


## GPS
* https://github.com/KumarRobotics/ublox.git
* `roslaunch robot_sensors ublox_device_rover.launch`
* `roslaunch robot_sensors ublox_device_base.launch`
* rviz_satellite
* https://github.com/gareth-cross/rviz_satellite.git


## EKF
* `roslaunch robot_sensors my_ekf_wheel_imu.launch`
* `roslaunch robot_sensors my_ekf.launch Fusing_GPS_Data:=false`
* `roslaunch robot_sensors my_ekf.launch Fusing_GPS_Data:=true`

## rviz
## bringup
* `TF`  `IMU`   `Arduino`  `ZED` `ydlidar` `GPS`
* `roslaunch robot_sensors midTank_bringup.launch ZED_publish_tf:=false`
* With zed odometry: `roslaunch robot_sensors midTank_bringup.launch ZED_publish_tf:=true`


## EKF
  odom0: wheel/odom
  odom0_config: [true, true, false,
                 false, false, true,
                 true,  true,  true,
                 false, false, true,
                 false, false, false]

  odom0_nodelay: true
  odom0_differential: true
  odom0_relative: false
  #   ======== ADVANCED PARAMETERS ======== 
  odom0_queue_size: 10

  imu0: imu/data
  imu0_config: [false, false, false,
                true,  true,  true,
                false, false, false,
                true,  true,  true,
                false,  false,  false]

  imu0_nodelay: false
  imu0_differential: false
  imu0_relative: false
  #   ======== ADVANCED PARAMETERS ======== 
  imu0_queue_size: 10
## px4安裝問題
GeographicLib exception: File not readable /usr/share/GeographicLib/geoids/egm96-5.pgm | Run install_geographiclib_dataset.sh script in order to install Geoid Model dataset!
* 參考 `https://github.com/mavlink/mavros/tree/master/mavros#required-dependencies`
* `wget https://raw.githubusercontent.com/mavlink/mavros/master/mavros/scripts/install_geographiclib_datasets.sh`
* `sudo chmod +x install_geographiclib_datasets.sh`
* `./install_geographiclib_datasets.sh`
## bag
roscd robot_sensors/bag

rosbag record -a
