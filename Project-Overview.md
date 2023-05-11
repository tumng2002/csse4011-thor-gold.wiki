# Scenario Description
This project involves the implementation of a Human Skeleton tracker with mmW Radar tracking. The AWR1843 radar sensor module will be used to gather input data regarding the human skeleton. This data will then be run through a convolutional neural network (CNN), with its output displayed on a 3D Display, showcasing the current motion of the skeletal body. 

> *esp for the base, what nodes do we need? How can we have 3?*

# Key Performance Indicators (KPIs)
There are several indicators of success for this project. They are listed below:
* **Interfacing with AWR1843 radar sensor module**: being able to read the data from the module itself and converting this into meaningful information regarding the skeletal position
* **Wireless communications**: able to communicate wirelessly between two nodes using MQTT (or BLE) to transfer the data from the AWR1843 radar sensor module
* **Model Visualisation**: providing a realtime 3D visualisation of the skeletal motion of the human body in front of the radar sensor
* **Model Accuracy**: having the model accurate such that the skeletal structure being displayed is representative of the current body's motions (30% error margin). 
* **Model Refresh Rate**: model refreshes at a sufficient rate. Minimal lag (less than 1 second delay) between user movement and visualisation response. 

* Feedback: Specific Measurable Achievable Relevant Time-Bound (SMART).

# System Overview
The following diagram details the methodology used for the overall system interaction.
![ProjectBlockDiagram](https://github.com/tumng2002/csse4011-thor-gold/assets/100106929/ed589f94-b206-495e-8878-35d80c023ee8)

# Sensor Integration
Sensors used:
* **AWR1843BOOST**- AWR1843 single-chip 76-GHz to 81-GHz automotive radar sensor evaluation module
  * Will be integrated to get the co-ordinates of the human skeleton in regards to the position of the module.

# Wireless Network Communication
The following diagram outlines the communication messages between nodes.
![MessageProtocolDiagram](https://github.com/tumng2002/csse4011-thor-gold/blob/main/diagram/Project-Message-Protocol.png)
TBD, but an idea could be we have two setups, one is for collecting data, the other is for the display. On the collecting data end, we have the AWR radar bringing in data, and then we have a node on that end that sends this data over to another node which is connected up to the ui. Can use MQTT to communicate between the two nodes, since MQTT might actually be better. 