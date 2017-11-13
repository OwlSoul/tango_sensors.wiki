# Introduction
This is a small tutorial to demonstrate "tango_sensors" app capabilities. By default, there are several transforms published together with raw data, to provide simple "switch on and demonstrate how it works" scenario. You are not advised to use these transforms in real applications, the point of the app is to provide raw data only.

# Demonstration

1. Launch your ROS master on the PC.

```ubuntu@ubuntu:~ roscore```

2. Launch "tango_sensors" app on the Tablet, connect to your ROS master. Enable all sensors (Pose estimation, Point Cloud, both cameras).

You can check if all topics are being displayed, and check if messages arrive (do this for Pose):

```ubuntu@ubuntu:~ rosnode list```

```ubuntu@ubuntu:~ rostopic list```

```ubuntu@ubuntu:~ rostopic hz /tango_sensors/tango_pose```

```ubuntu@ubuntu:~ rostopic hz /tango_sensors/point_cloud```

3. Launch rviz.
```ubuntu@ubuntu:~ rviz```

Add topic "by topic", all of them: color camera, fisheye camera, point cloud, pose and pose_pcl (pose published with point cloud). Move around with your tango, see how it works. Basically, this is it.

