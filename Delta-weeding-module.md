# Concept
Develop a Delta robot module that can perform weeding when attached to a UGV. Suitable for immature row crops, to a height of ~10cm.

Iterating on the [Nindamini proof of concept](https://github.com/AutoRoboCulture/Nindamani-the-weed-removal-robot)

  ![](https://github.com/samuk/Nindamani-the-weed-removal-robot/blob/master/demo/Nindamani-gif%202.gif?raw=true)


# Open weeding Delta spec

- ~6kg mass
- ~500g payload
- 340 mm work area
- +/- 15cm work height
- Input voltage 24v

This is the approximate style of Delta
![](https://raw.githubusercontent.com/samuk/Sawppy_Rover/e5f680594240ed2d8a4927f3c0a8c97fe7f28924/modifications/Ag/photos/delta.png)

# Reference Hardware
- 3x [3d print - corner.stl](https://openbuilds.com/builds/m3delta.1022/) for triangle - Todo
- 1x 3d print - centrehub.stl - Todo
- 1x [3d print - plate.STL](https://www.thingiverse.com/thing:1249297/files)  
- 3x [20x40? aluminium extrusion](https://openbuildspartstore.com/v-slot-20x40-linear-rail/) for 'triangle'
- 3X [Aluminum threaded bar/ carbon fiber arms](https://www.tunmaker.tn/2018/06/19/delta-robot-project/) 
- 3X [Linear actuators](https://www.aliexpress.com/item/32838215862.html)
- 1X  Weed clearing actuator, using vertical rotation - To be validated

Centrehub.stl
![](https://github.com/samuk/Sawppy_Rover/blob/main/modifications/Ag/centre.png?raw=true)

# Reference Electronics

- 1x [Jetson Nano or better](https://www.jetsonhacks.com/2020/05/04/spi-on-jetson-using-jetson-io/)
- 1x [Canbus shield](https://wiki.seeedstudio.com/2-Channel-CAN-BUS-FD-Shield-for-Raspberry-Pi/)
- 3X [Stealth controllers](https://github.com/jkirsons/stealth-controller)
- 3X [5010 motors](https://www.aliexpress.com/item/32517972556.html)
- 1x [Luxonis Oak D](https://shop.luxonis.com/products/1098obcenclosure)
- 3x [Benewake TOF](https://www.aliexpress.com/item/32958364902.html)

Or do we start with 
- 3X [IP65 Nema23 steppers](https://www.omc-stepperonline.com/waterproof-stepper-motor/p-series-ip65-waterproof-nema-24-closed-loop-stepper-motor-3nm-424-92oz-in-with-encoder-1000ppr-4000cpr.html) 
- 3X [Stepper drivers](https://www.aliexpress.com/item/32714985325.html)
and do BLDC later?


These components need to be assembled, tested & documented.

# Reference software
- Ubuntu 20.04 LTS
- [Realtime kernel](https://orenbell.com/?p=436)
- ROS2 Dashing
- [Nindamani weeding ROS2 stack](https://github.com/samuk/Nindamani-the-weed-removal-robot)
- [DepthAI-ROS](https://github.com/luxonis/depthai-ros)

# Software Todo

- Install Nindami on 20.04
- Adapt Nindamani for [BLDC](https://github.com/samuk/Nindamani-the-weed-removal-robot/tree/master/stepper_control)
- Add support for TOF sensors/ height adjustment
- Publish speed control ROS2 messages to slow down/stop UGV
- Improve weed/row recognition algorithms

# Datasets
[1300 images of sesame/weeds](https://www.kaggle.com/ravirajsinh45/crop-and-weed-detection-data-with-bounding-boxes)

# Learning models
[OpenCV / YLOV3](https://github.com/ravirajsinh45/Crop_and_weed_detection)

# Delta notes

[Inverse Kinematics](https://github.com/giridharanponnuvel/Delta-Robot-Inverse-Kinematics)

[Commercial Igus with 3x linear actuator](https://www.igus.co.uk/product/20433?artNr=DLE-DR-0001)

[Delta X1](https://store.deltaxrobot.com/products/delta-x-basic-kit) 

[TlAlexander planetary gear](https://github.com/tlalexander/brushless_robot_arm#readme)

![https://openbuilds.com/builds/m3delta.1022/](https://openbuilds.com/attachments/20140724_222827-jpg.3669/)






