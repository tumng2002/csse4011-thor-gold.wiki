# Scenario Description
This project involves the implementation of a Human Skeleton tracker with mmW Radar tracking. The AWR1843 radar sensor module will be used to gather input data regarding the human skeleton in the form of a 5D point cloud. Each point consists of the following information:
* x, y, z spatial coordinates of the point
* doppler velocity
* signal intensity

The radar point cloud will then be run formatted to run through a convolutional neural network (CNN), with the networks outputs being a set of 15 3D joint points on a human skeleton model. When tracking a skeleton, the key points of articulation that can be tracked in order to accurately capture the movement of the body include:

* Head: The top of the neck where it connects to the skull.
* Shoulders: The point where the upper arm connects to the torso.
* Elbows: The point where the forearm connects to the upper arm.
* Wrists: The point where the hand connects to the forearm.
* Hips: The point where the legs connect to the torso.
* Knees: The point where the lower leg connects to the upper leg.
* Ankles: The point where the foot connects to the lower leg.

These joint points will then be sent across the cloud using MQTT, to be displayed on a VGA screen that will be controlled using an ESP32-C3. 

# Key Performance Indicators (KPIs)
There are several indicators of success for this project. They are listed below:
* **Interfacing with AWR1843 radar sensor module**: parse the UART packets sent from the radar module and convert the cloud of data points into a 8x8x5 featuremap to be inputted into the CNN. The cloud of data points are made up of x,y,z co-ordinates, an intensity value and the doppler velocity.

* **Wireless communications**: wirelessly transfer the 15 3D joint data points between ESP modules via MQTT.

* **Model Visualisation**: providing a realtime 3D visualisation of the skeletal motion of the human body in front of the radar sensor using a VGA display or onto a 3D display on the PC with data fed from the cloud.

* **Model Accuracy**: having the model accurate such that the skeletal structure being displayed is representative of the current body's motions (30% error margin). 
* **Model Refresh Rate**: model refreshes at a sufficient rate. Minimal lag (less than 3 second delay) between user movement and visualisation response. 


# System Overview
The following diagram details the methodology used for the overall system interaction.
![ProjectBlockDiagram](https://github.com/tumng2002/csse4011-thor-gold/assets/100106929/7be53e1b-96b6-454b-9162-99d786c5104e)

# Sensor Integration
Sensors used:
* **AWR1843BOOST**- AWR1843 single-chip 76-GHz to 81-GHz automotive radar sensor evaluation module
  * The mmWave radar sensor is a Frequency-Modulated Continuous Wave (FMCW) radar sensor that can detect the range, velocity, and angle of objects.
  * It will be integrated to get the coordinates, doppler velocity and intensity of the human skeleton in regards to the position of the module. This data will be then converted into 19 3D co-ordinates indicating the human body joint positions. 
* To operate the device, we will send configuration info to the device using the CLI via UART and then wait for a response from the AWR1843 which will be organised into a Type Length Value (TLV) structure and sent back to the computer as a packet with a frame header and a TLV:
<img src="https://github.com/tumng2002/csse4011-thor-gold/blob/main/diagram/packet.png" alt="TLV Packet Structure" width="300" height="500">

* Each TLV item contains a data type and a payload which contains the information required. For this project, the type identifier that will mainly be used is '1' which corresponds to the Radar's Detected Points. This means that the radar will be sending back an array of detected points where each point is represented by 16 bytes giving position and radial doppler velocity, as shown in the table.
<img src="https://github.com/tumng2002/csse4011-thor-gold/blob/main/diagram/table.png" alt="TLV Payload Info" width="400" height="300">

# Data Pre-processing and CNN
* The input to the MARS model is a 5D time-series point cloud and the output is 3D joint coordinates. The CNN architecture is shown below. 
![CNNArchitecture](https://github.com/tumng2002/csse4011-thor-gold/blob/main/diagram/CNNArchitecture.png)
* Ref: (An & Ogras, 2021)

# Wireless Network Communication
The following diagram outlines the communication messages between nodes.
![MessageProtocolDiagram](https://github.com/tumng2002/csse4011-thor-gold/blob/main/diagram/d2.png)
