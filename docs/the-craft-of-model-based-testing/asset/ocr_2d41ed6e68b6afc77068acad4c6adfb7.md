![](bbox=[0.106, 0.116, 0.846, 0.268])

Figure 1.2 SysML diagram of the Garage Door Controller.

floor and an obstacle sensor. These latter two devices operate only when the garage door is closing. While the door is closing, if either the light beam is interrupted (possibly by a pet) or if the door encounters an obstacle, the door immediately stops, and then reverses its direction. To reduce the size of models in subsequent chapters, only the light beam sensor is considered. The corresponding analyses for the obstacle sensor are almost identical. When the door is in motion, either closing or opening, and a signal from the control device occurs, the door stops. A subsequent control signal starts the door in the same direction as when it was stopped. Finally, there are sensors that detect when the door has moved to one of the extreme positions, either fully open or fully closed. When either of these occurs, the door stops. Figure 1.2 is a SysML context diagram of the Garage Door Controller.

In most garage door systems, there are several control devices: a digital keyboard mounted outside the door, a separately powered button inside the garage, and possibly several in-car signaling devices. For simplicity, we collapse these redundant signal sources into one device. Similarly, as the two safety devices generate the same response, we will drop consideration of the obstacle sensor and just consider the light beam device.

# 1.8.3 Additional Examples

There are several other examples that are used to illustrate and compare modeling theory and techniques: these are deliberately chosen to illustrate model-specific features. Table 1.4 describes the utility of various modeling choices on the examples in Table 1.5.