This package wraps tango_sensors application.

* Maintainer: Yury D. <SoulCrash@yandex.ru>
* Author: Yury D.
* Licence: MIT
* Source: https://github.com/YuryXW/tango_sensors

## 1. App Summary

Tango Sensors is an Android application designed to publish Tango related data to ROS. It is tested and is guaranteed to work only on Yellowstone tablet with Kit-Kat Android. App is using only standard ROS messages, thus no additional software is required. Supported sensors are Pose, Point Cloud and both cameras (color and fisheye). 

App is designed to provide data as fast as possible, which creates a bottleneck when using WiFi connection. Limiting publish rate for images and point cloud in case you use Wireless connection (can be done in app dashboard), or using wired connection to ROS master (USB Tethering) is recommended. Note that Point Cloud message is the most resource-consuming, taking up to 5-6 MB/s when there's a lot of points. Images at high resolution will also take significant part of your bandwidth. Play up with settings to reduce publish rate and/or image size and compression to reduce bottleneck effect.

Current acheived rates for message publishing are:
* Up to 100 HZ for Pose (technical limit of Tango pose estimation).
* Up to 5 HZ for Point Cloud (technical limit of Tango point cloud calculation)
* Up to 30 HZ for both imagess, but generally lower, heavily dependent on resolution you've chosen. For 320x240 image publish rate is about 15-18HZ. All images are being compressed to JPEG before publishing. Using all sensors together will reduce publish rate for about 50% on WiFi.

