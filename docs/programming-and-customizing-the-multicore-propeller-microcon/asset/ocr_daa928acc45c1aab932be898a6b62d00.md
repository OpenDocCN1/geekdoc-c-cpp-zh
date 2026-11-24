keyboard and buffers any key presses. The application object can then call the Keyboard object's key method to get the latest buffered key press (or find out that there's nothing in the buffer) whenever it has time. Another example is the Sigma-Delta ADC object, which is designed to provide digitized analog voltage measurements and will be demonstrated in Chap. 4. This object's Start method is designed to receive a variable's memory address from the application object. After the Sigma-Delta ADC object's Start method launches its analog-to-digital conversion code into a new cog, that cog always copies the most recently measured voltage value into the parent object's variable that was set aside for receiving the measurements. In either case, the end result is a simple and easy-to-use interface, which, in turn, tends to be bug-free because all the application code has to concern itself with using the information it has received.

# Object Design Guidelines

If you plan on designing a building block object that launches a process into another cog, either for an application or for the Propeller Object Exchange, the Start and Stop method conventions introduced in the previous chapter are crucial, and designing a bug-free interface that communicates with other objects through shared memory is equally crucial.

Figure 3-4 shows an example of one of the ways a building block object that has launched a process (either a method or some assembly code) into another cog can provide an information bridge between the two cogs. This figure shows a call to one of its methods after the object has launched a cog as a result of a call the application object made to the building block object's Start method. To exchange information

![](bbox=[0.146, 0.603, 0.765, 0.883])

Figure 3-4 Cog information exchanges with object.method calls.