# DISPLAY 15.1 Example Inheritance Hierarchy for Home Automation Devices

![](bbox=[0.1, 0.13, 0.85, 0.48])

An object of type DoorDevice or ThermostatDevice includes functions and variables defined in Device, such as model and serialNumber.

The status() function can be overridden. If a DoorDevice object is treated like a Device object, then calling status() will invoke DoorDevice's status() function, not Device's status() function. This is necessary when the Device class doesn't know what to return as a status and only the derived classes can return the information.

public string variable in the Device class. This saves us the work of redefining the code and variables from the Device class.

We can specify the status() function to behave a bit differently. When we define the same function in both the base and derived classes then we will see later in the chapter that we have two options: redefine the function or override the function. In this case we want to override the function. If we had an object thermostat of type ThermostatDevice, but then treat thermostat instead like it is of type Device (for example, by passing thermostat to a function where the parameter is defined to be of type Device), then invoking status() will call the definition associated with ThermostatDevice rather than the definition associated with Device. This behavior is important in this case because the Device class doesn't know what to return as the status! This topic is explored in more detail in section 15.3.