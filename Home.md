Welcome to the robot_sensors wiki!


# Launch
## imu
* Publisher and 3D visualization:
> `roslaunch robot_sensors razor-pub-and-display.launch`
* Publisher only:
> `roslaunch robot_sensors razor-pub.launch`
* Publisher only with diagnostics:
> `roslaunch robot_sensors razor-pub-diags.launch`
* 3D visualization only:
> `roslaunch robot_sensors razor-display.launch`
* `roslaunch robot_sensors my_razor-pub.launch`
## base_link
* `roslaunch robot_sensors my_bigTank_arduino_tf.launch`
* `roslaunch robot_sensors my_midTank_arduino_tf.launch`
* `roslaunch robot_sensors my_midTank_arduino_NO_tf.launch`
* `roslaunch robot_sensors midtank_tf.launch.xml`
## EKF
* `roslaunch robot_sensors my_ekf_wheel_imu.launch`
## rviz
* `rosrun rviz rviz -d `rospack find robot_sensors`/rviz/odom.rviz`
