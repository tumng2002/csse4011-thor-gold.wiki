# Scenario Description
This project involves the implementation of a Human Skeleton tracker with mmW Radar tracking. The AWR1843 radar sensor module will be used to gather input data regarding the human skeleton. This data will then be run formatted to run through a convolutional neural network (CNN), with the networks outputs being 19 joint points on a human skeleton model. When tracking a skeleton, the key points of articulation that can be tracked in order to accurately capture the movement of the body include:

** Head: The top of the neck where it connects to the skull.
** Shoulders: The point where the upper arm connects to the torso.
** Elbows: The point where the forearm connects to the upper arm.
** Wrists: The point where the hand connects to the forearm.
** Hips: The point where the legs connect to the torso.
** Knees: The point where the lower leg connects to the upper leg.
** Ankles: The point where the foot connects to the lower leg.

These joint points will then be sent across the cloud using MQTT, to be displayed on a VGA screen that will be controlled with an ESP32-C3. 

# Key Performance Indicators (KPIs)
There are several indicators of success for this project. They are listed below:
* **Interfacing with AWR1843 radar sensor module**: parse the UART packets sent from the radar module and convert the cloud of data points into a 8x8x5 featuremap to be inputted into the CNN. The cloud of data points are made up of x,y,z co-ordinates, an intensity value and the doppler velocity.

* **Wireless communications**: wirelessly transfer the 19 3D joint data points between ESP modules via MQTT.

* **Model Visualisation**: providing a realtime 3D visualisation of the skeletal motion of the human body in front of the radar sensor using a VGA display with data fed from the cloud.

* **Model Accuracy**: having the model accurate such that the skeletal structure being displayed is representative of the current body's motions (30% error margin). 
* **Model Refresh Rate**: model refreshes at a sufficient rate. Minimal lag (less than 1 second delay) between user movement and visualisation response. 


# System Overview
The following diagram details the methodology used for the overall system interaction.
![ProjectBlockDiagram](https://github.com/tumng2002/csse4011-thor-gold/blob/main/diagram/d1.png)

# Sensor Integration
Sensors used:
* **AWR1843BOOST**- AWR1843 single-chip 76-GHz to 81-GHz automotive radar sensor evaluation module
  * Will be integrated to get the co-ordinates, doppler velocity and intensity of the human skeleton in regards to the position of the module. This data will be then converted into 19 3D co-ordinates indicating the human body joint positions. 

# Wireless Network Communication
The following diagram outlines the communication messages between nodes.
![MessageProtocolDiagram](https://github.com/tumng2002/csse4011-thor-gold/blob/main/diagram/d2.png)
