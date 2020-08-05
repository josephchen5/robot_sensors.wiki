Welcome to the robot_sensors wiki!
印表機驅動  http://download.ebz.epson.net/dsc/search/01/search/searchModule

* `sudo apt-get install synaptic`
* `sudo apt-get install gparted`
* `sudo apt-get install gedit`
* `sudo apt-get install kolourpaint4`
* `sudo ntfsfix /dev/sdb1`

<?xml version="1.0"?>
<?xml version="1.0" encoding="UTF-8"?>
* `sudo apt-get install terminator`

[使用參考](https://dotblogs.com.tw/jason_wang/2016/12/07/linux_terminator)

[Open Broadcaster Software](https://obsproject.com/wiki/install-instructions#linux)

[NoMachine for Everybody](https://www.nomachine.com/download/linux&id=1)


### 調整螢幕解析度
[參考](https://shannon112.blogspot.com/2017/08/parallelsubuntu-800x600-for-mac.html)
* `sudo xdiagnose`
* `sudo reboot`

[調整遠端參考](https://poychang.github.io/change-ubuntu-screen-resolution-host-on-virtualbox/)


### Wubi for Ubuntu 18.04.1
https://github.com/hakuna-m/wubiuefi/releases
https://blog.xuite.net/yh96301/blog/39114583-Windows+7+%E5%AE%89%E8%A3%9D+Ubuntu

#### odroid   ################ 客戶
* `export ROS_MASTER_URI=http://192.168.43.196:11311`
* `export ROS_IP=192.168.43.84`
#### Pc  ################host
* `export ROS_IP=192.168.43.196`



### Create a ROS Workspace
* `mkdir -p ~/catkin_ws/src`
* `cd ~/catkin_ws/`
* `catkin_make`
* `echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc`
* `printenv | grep ROS`
* `git clone XXXXXXX    -b indigo-devel`
* `git clone XXXXXXX     -b kinetic-devel ` 
* `rosdep install -y --from-paths src --ignore-src --rosdistro $ROS_DISTRO`
* `rosdep install --from-paths src --ignore-src`
* `rosdep install -y -r --from-paths src --ignore-src`
* `rosdep install -r --from-paths . --ignore-src`
* sudo chmod +x ./OOXX.run #賦予run檔有執行權限


# udev
## usb port command
* `lsusb`
* `ls /dev/ttyUSB*`
* `ls -l /dev |grep ttyUSB`
* `ls /dev/ttyACM*`
* `ls -l /dev|grep ttyACM`
* `ls /dev/video*`
* `ls -l /dev|grep video`
* `sudo chmod a+rw /dev/ttyACM0`
* `sudo chmod a+rw /dev/input/js0`

## usb device udev install
* `roscd robot_sensors/rules`
* `sudo chmod +x initenv.sh`
* `sudo sh initenv.sh`
* `cd /etc/udev/rules.d`

* `sudo gedit /etc/udev/rules.d/razor_imu_9dof.rules`
* `sudo cp razor_imu_10736.rules`
* `sudo rm razor_imu_10736.rules`

## ROS_multiMachine install
https://github.com/Hypha-ROS/hypharos_racecar/tree/ver.1-release/document/ROS_multiMachine
* `roscd robot_sensors/wifi`
* `sudo chmod +x wifi.sh`
* `sudo sh wifi.sh`


# Launch
## Teleop
* `ls /dev/input/`
* `ls -l /dev/input/jsX`
* `sudo chmod a+rw /dev/input/jsX`
* `rosparam set joy_node/dev "/dev/input/jsX"`
* `rosrun joy joy_node`
* `roslaunch robot_sensors xbox360_teleop.launch`
* `sudo apt-get install ros-indigo-turtlebot-teleop`
* `roslaunch robot_sensors keyboard_teleop.launch`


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
## bno055_usb_stick
> `git clone https://github.com/josephchen5/bno055_usb_stick.git`
> `git clone https://github.com/yoshito-n-students/bno055_usb_stick_msgs`
bno055_usb_stick_msgs https://github.com/yoshito-n-students/bno055_usb_stick_msgs
* `roslaunch bno055_usb_stick bno055_usb_stick.launch `
* `roslaunch robot_sensors bno055_usb_stick.launch `




## px4
* `sudo apt-get install ros-indigo-mavros`
* `sudo apt-get install ros-kinetic-mavros`
* `roslaunch robot_sensors px4.launch `
* `roslaunch robot_sensors my_px4.launch `

## ydlidar
* `roslaunch robot_sensors lidar_view.launch`
* `roslaunch robot_sensors lidar.launch`
## ZED
* `roslaunch robot_sensors zed_display.launch`
* `roslaunch robot_sensors zed.launch`
* // A) With zed odometry:
* // B) With rtabmap odometry:

## usb_cam
[ros usb_cam](http://wiki.ros.org/usb_cam)
* `sudo apt-get install v4l-utils`
* `ls /dev/video*`
* `roslaunch robot_sensors usb_cam.launch video_device:=/dev/video1 image_view:=false`
* `rosrun camera_calibration cameracalibrator.py --size 8x6 --square 0.025 image:=/usb_cam/image_raw camera:=/usb_cam`

## base_link
git clone https://github.com/josephchen5/ros_arduino_bridge.git -b ekf-devel
* `roslaunch robot_sensors TankTB400_arduino.launch publish_tf:=false`
* `roslaunch robot_sensors my_bigTank_arduino_tf.launch`
* `roslaunch robot_sensors my_midTank_arduino_tf.launch`
* `roslaunch robot_sensors my_midTank_arduino_NO_tf.launch`

## rtabmap

* `roslaunch robot_sensors zed_rtabmap.launch` 
* `roslaunch robot_sensors my_rtabmap.launch rtabmap_approx_sync:=false`     (exact sync)
* use lidar scan
* `roslaunch robot_sensors my_rtabmap.launch rtabmap_approx_sync:=true subscribe_scan:=true Grid_FromDepth:=false`      (approx sync)


* // B) With zed odometry
* `roslaunch rtabmap_ros rtabmap.launch rtabmap_args:="--delete_db_on_start" depth_topic:=/camera/depth/depth_registered frame_id:=zed_camera_center approx_sync:=false visual_odometry:=false odom_topic:=/camera/odom rviz:=true rtabmapviz:=false`

## fiducial_slam
* `roslaunch robot_sensors aruco_detect.launch`   
* `roslaunch robot_sensors fiducial_slam.launch`
* `roslaunch robot_sensors fiducial_rviz.launch`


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
* `robot_sensors/rviz/rbx1_nav.rviz`



## bringup
* `TF`  `IMU`   `Arduino`  `ZED` `ydlidar` `GPS`
* `roslaunch robot_sensors midTank_bringup.launch ZED_publish_tf:=false`
* With zed odometry: `roslaunch robot_sensors midTank_bringup.launch ZED_publish_tf:=true`
* `roslaunch robot_sensors TankTB400_bringup.launch`


## gmapping
* `roslaunch robot_sensors my_gmapping_rbx1.launch`
* `roslaunch robot_sensors my_gmapping.launch`

## move_base
* `roslaunch robot_sensors my_move_base.launch`
* `roslaunch robot_sensors midtank_tf.launch.xml`
* `roslaunch robot_sensors my_midTank_arduino_tf.launch`
* `roslaunch robot_sensors lidar.launch`
* `roslaunch robot_sensors fake_move_base_blank_map.launch`
* `ros-kinetic-map-server`
* `rosparam delete /move_base`
* `roslaunch robot_sensors fake_move_base_map_with_obstacles.launch`
* `roslaunch robot_sensors move_base_blank_map_with_scan.launch`
* `roslaunch robot_sensors midTank_move_base.launch`
* `roslaunch robot_sensors turtlebot_move_base.launch`
* `roslaunch robot_sensors hypharos_minibot_move_base.launch`
* `roslaunch robot_sensors midTank_move_base_rbx1.launch`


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

cd '/media/nvidia/D5F2-E89E' 

rosbag record /wheel/odom /camera/odom /mavros/imu/data /gps/fix /scan /camera/depth/depth_registered /camera/rgb/camera_info /camera/rgb/image_rect_color

rosbag record -a

Node [/ekf_se_odom]

Subscriptions: 

 * /camera/odom [nav_msgs/Odometry]
 * /mavros/imu/data [sensor_msgs/Imu]
 * /set_pose [unknown type]
 * /tf [tf2_msgs/TFMessage]
 * /tf_static [tf2_msgs/TFMessage]
 * /wheel/odom [nav_msgs/Odometry]

Node [/ekf_se_map]


Subscriptions: 
 * /mavros/imu/data [sensor_msgs/Imu]
 * /odometry/gps [nav_msgs/Odometry]
 * /set_pose [unknown type]
 * /tf [tf2_msgs/TFMessage]
 * /tf_static [tf2_msgs/TFMessage]
 * /wheel/odom [nav_msgs/Odometry]


Node [/navsat_transform]


Subscriptions: 
 * /gps/fix [sensor_msgs/NavSatFix]
 * /imu/data [unknown type]
 * /odometry/filtered_map [nav_msgs/Odometry]
 * /tf [tf2_msgs/TFMessage]
 * /tf_static [tf2_msgs/TFMessage]


Node [/rtabmap/rtabmap]

Subscriptions: 
 * /camera/depth/depth_registered [sensor_msgs/Image]
 * /camera/rgb/camera_info [sensor_msgs/CameraInfo]
 * /camera/rgb/image_rect_color [sensor_msgs/Image]
 * /odometry/filtered [nav_msgs/Odometry]
 * /rtabmap/goal [unknown type]
 * /rtabmap/goal_node [unknown type]
 * /rtabmap/move_base/feedback [unknown type]
 * /rtabmap/move_base/result [unknown type]
 * /rtabmap/move_base/status [unknown type]
 * /scan [sensor_msgs/LaserScan]
 * /tf [tf2_msgs/TFMessage]
 * /tf_static [tf2_msgs/TFMessage]

http://kuster.pixnet.net/blog/post/17561560-%E8%A7%A3%E6%B1%BAsudo%E6%99%82%E9%96%93%E9%8C%AF%E8%AA%A4%E3%80%81%E8%9E%A2%E5%B9%95%E8%A7%A3%E6%9E%90%E5%BA%A6%E3%80%81%E9%81%A0%E7%AB%AF%E4%BB%8B%E9%9D%A2

sudo gedit /etc/X11/xorg.conf

Section "Monitor"
        Identifier      "Generic Monitor"
        Option          "DPMS"
        HorizSync       30-70
        VertRefresh     50-160
EndSection



Section "Screen"
        Identifier      "Screen0"
        Device          "945GM"
        Monitor         "Acer AL1711"
        DefaultDepth    24
        SubSection "Display"
               Depth           16
               Modes           "1024x768" 
        EndSubSection
EndSection


# If you change this file, run 'update-grub' afterwards to update
# /boot/grub/grub.cfg.
# For full documentation of the options in this file, see:
#   info -f grub -n 'Simple configuration'

GRUB_DEFAULT=0
GRUB_HIDDEN_TIMEOUT=0
GRUB_HIDDEN_TIMEOUT_QUIET=true
GRUB_TIMEOUT=10
GRUB_DISTRIBUTOR=`lsb_release -i -s 2> /dev/null || echo Debian`
GRUB_CMDLINE_LINUX_DEFAULT="splash quiet"
GRUB_CMDLINE_LINUX=""

# Uncomment to enable BadRAM filtering, modify to suit your needs
# This works with Linux (no patch required) and with any kernel that obtains
# the memory map information from GRUB (GNU Mach, kernel of FreeBSD ...)
#GRUB_BADRAM="0x01234567,0xfefefefe,0x89abcdef,0xefefefef"

# Uncomment to disable graphical terminal (grub-pc only)
#GRUB_TERMINAL=console

# The resolution used on graphical terminal
# note that you can use only modes which your graphic card supports via VBE
# you can see them in real GRUB with the command `vbeinfo'
#GRUB_GFXMODE=1280x800

# Uncomment if you don't want GRUB to pass "root=UUID=xxx" parameter to Linux
#GRUB_DISABLE_LINUX_UUID=true

# Uncomment to disable generation of recovery mode menu entries
#GRUB_DISABLE_RECOVERY="true"

# Uncomment to get a beep at grub start
#GRUB_INIT_TUNE="480 440 1"
GRUB_GFXPAYLOAD_LINUX=None


