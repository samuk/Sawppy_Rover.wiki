# Concept
Develop a Delta robot module that can perform weeding when attached to a UGV

# Open weeding Delta spec

- 6kg mass
- 500g payload
- 340 mm work area
- Input voltage 24v

# Reference hardware

- 1X [Delta X1 dimensioned frame](https://store.deltaxrobot.com/products/delta-x-basic-kit)
- 1x [Jetson Nano](https://www.jetsonhacks.com/2020/05/04/spi-on-jetson-using-jetson-io/)
- 1x [Canbus shield](https://wiki.seeedstudio.com/2-Channel-CAN-BUS-FD-Shield-for-Raspberry-Pi/)
- 3X [Stealth controllers](https://github.com/jkirsons/stealth-controller)
- 3X [5010 motors](https://www.aliexpress.com/item/32517972556.html)
- 1x [Luxonis Oak D](https://shop.luxonis.com/products/1098obcenclosure)
- 3x [Benewake TOF](https://www.aliexpress.com/item/32958364902.html)

# Reference software
- 20.04 LTS
- Dashing
- [Nindamani ROS2 stack](https://github.com/samuk/Nindamani-the-weed-removal-robot)

# Software spec

Todo

# Datasets
[1300 images of sesame/weeds](https://www.kaggle.com/ravirajsinh45/crop-and-weed-detection-data-with-bounding-boxes)

# Learning models
[OpenCV / YLOV3](https://github.com/ravirajsinh45/Crop_and_weed_detection)

#Delta notes
Plus 3x https://www.youtube.com/watch?v=pJujo6vke9Y

This is how the pro's do it 3x linear actuator: https://www.igus.co.uk/product/20433?artNr=DLE-DR-0001
Budget linear actuator https://www.aliexpress.com/item/32838215862.html 


https://github.com/renderedSafe/ros2-swervedrive-controller unclear what this does.

How do yoy get a nindami delta on this: https://www.thingiverse.com/thing:1583399

