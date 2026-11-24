
```
sleep(1)
led.value = 1 # full brightness
sleep(1)
```

Now run the code:

```
sudo python3 HelloWorld2.py
```

You will see the brightness change every second.

And one more thing, here is how to change your brightness in a continuous fashion:

```
from gpiozero import PWMLED
from signal import pause

led = PWMLED(12)

led.pulse()

pause()
```

With this code, we see a smooth continuous brightening and darkening of the LED.

Boy, you accomplished a lot in this chapter. You have now started to see the possibilities of physical computing. And you have a blue LED!

### THE LED CHANGING IS NOT TOTALLY SMOOTH

![](img/dcee1ad8be3cf272156328b546ca6285_503_0.png)

Turns out that the way the Raspberry Pi Linux operating system works, your program is not the only thing running at the same time. If you want to see everything that is running on your Raspberry Pi, type `ps axf` at your command-line prompt on your terminal. You will be amazed at what is running on your Raspbian Pi. Because the operating system on the Raspberry Pi is multitasking, meaning more than one task runs at a time, sometimes your PWM task (as it is being run in software) does not get the CPU quite when it wants and that is why there is just a little bit of jitter in the LED. The Raspberry Pi does have two hardware PWM GPIO pins, which can be used if you aren’t using the audio output on the Raspberry Pi. On a Raspberry Pi 3B+ you will barely notice it, but you will on slower Pi versions.

## Chapter 2

### No Soldering! Grove Connectors for Building Things

Okay, okay. We all have been talking about Python for the past several hundred pages. Time to build something! But before we get to that, we need to talk about how to plug things together.

Grove is a modular, standardized connector prototyping system. Grove takes a building-block approach to assembling electronics. Compared to the jumper or solder-based system, it is easier to connect, experiment, and build, and it simplifies the learning system, but not to the point where it becomes dumbed down. Some of the other prototype systems out there take the level down to building blocks. There is good stuff to be learned that way, but the Grove system allows you to build real systems. However, it requires some learning and expertise to hook things up.

The Grove system consists of a base unit and various modules (with standardized connectors).

The base unit, generally a microprocessor, allows for easy connection of any input or output from the Grove modules, and every Grove module typically addresses a single function, from a simple button to a more complex heart-rate sensor.

You don't need a base unit to connect up to Grove modules. You can use a cable (Grove-to-pin-header converter) to run from the pins on the Raspberry Pi or Arduino to the Grove connectors. See some examples of how to do this later in this chapter.

### So What Is a Grove Connector?

Normally, when you're wiring up a board, you have to pay attention. If you plug things in backwards or connect boards incorrectly, you can damage or destroy boards. All it takes is an incorrectly attached wire, and your board is gone forever.

The Grove system, however, works differently. It allows you to connect up boards while taking no chances on hooking up power and ground incorrectly.

A Grove connector is a four-pin standardized size connector used to plug into base units and Grove modules. Figure 2-1 shows the male Grove connector. These standardized connectors (common to all types of Grove connectors) are the key to making this system work. They are keyed so that you cannot plug them in backwards, and the four types of connectors (see “The Four Types of Grove Connectors,” later in this chapter) are all designed so that if you plug the wrong type of device into the wrong type of base unit, there is no problem. They aren’t destroyed; they just won’t work. This is a good thing, a very good thing.

![](img/dcee1ad8be3cf272156328b546ca6285_505_0.png)

FIGURE 2-1: A Grove connector.

The one exception would be if you plugged in a 3.3V I2C Grove module that is non-5V tolerant into a 5V I2C Grove connector you could fry the device. In this book, we avoid such situations by making sure everything we do is 5V!

### Selecting Grove Base Units

A Grove base unit is a controller or shield to which you attach the Grove modules. The base unit provides the processing power, and the modules offer the input sensors and output actuators of your system.

### For the Arduino

We mostly talk about the Raspberry Pi in this book, but there are other computers out there too! Arduinos are one of the more popular ones. There are a number of good base unit shields available for the Arduino that provide a lot of Grove connectors. Figure 2-2 shows the base unit designed to plug into an Arduino Uno. They are also available for the Arduino Mega, Due, and others.

![](img/dcee1ad8be3cf272156328b546ca6285_506_0.png)

FIGURE 2-2: The Arduino Uno Grove base board.

Some Arduino boards, such as the Mini Pro LP (see Figure 2-3), have Grove connectors built right into the board so you don't even need a base unit.

![](img/dcee1ad8be3cf272156328b546ca6285_507_0.png)

FIGURE 2-3: The Arduino Mini Pro LB board with Grove.

### Raspberry Pi Base Unit — the Pi2Grover

On the Raspberry Pi side, the pickings are much slimmer. The base unit devices available tend to be “too smart” and isolate you from the Raspberry Pi hardware and software. This is a huge problem when you want to connect to hardware using Python. You prefer a solution that is closer to the hardware for learning and flexibility. You can still mask the complexity with software drivers.

The base unit we will be using is the Pi2Grover base unit. It basically is just a level shifter (from the Raspberry Pi 3.3V to 5V for all the Grove sensors), and it does not get in the way of writing drivers in Python. (See Figure 2-4.)

### A TOAST OF WATER TO VOLTAGES

Hmmm. What is the difference between 3.3V and 5V? V refers to voltage, which is similar to the water pressure in a pipe. The higher the pressure, the more water comes out. With voltage, the higher the voltage, the more current (like water) will come out of the pipe. If the water pressure is too high, it can break the pipe. Similarly, if the voltage is too high, you can break the computer input. Raspberry Pi’s are pretty particular about liking only 3.3V on their input lines and can be damaged if you apply higher voltages (like 5V). This is another reason we like to use the Pi2Grover, because it converts and buffers all the lines from the Raspberry Pi back and forth from 3.3V to 5V with no problem.

One more thing about voltages. Voltages are always measured with reference to something, usually called ground. This is why grounds are so important to connect and to have a common ground so your voltages running around always know to what they are referenced.

Not having a common ground in a system (thus confusing the voltages!) leads to very flaky behavior. This leads to the Second Law of Shovic, “You can always trust your mother, but you can never trust your ground.” For those who may be interested in what the First Law of Shovic is, that one is a bit easier to understand. The First Law is “it works better if you plug it in!”

![](img/dcee1ad8be3cf272156328b546ca6285_508_0.png)

FIGURE 2-4: The Pi2Grover board at work on the Raspberry Pi.

### I DON'T WANT TO USE A BASE UNIT!

You do not have to have a hat or shield to use Grove with your Raspberry Pi or Arduino. All you need is to connect the I2C, digital, or analog inputs to the Grove devices by using a Grove-to-pin-header converter.

### The Four Types of Grove Connectors

Now, let's talk about some of the specifics of each of the four types of connectors. First of all, all Grove cables are physically identical and can be interchanged. The differences are in the signal types they provide. Now, note! You will never short out power and ground by plugging in one type of Grove connector in the other. Although you do need to be careful and think about what you are doing, it is a lot less risky than soldering or using jumpers to wire up devices to your Pi or Arduino.

Generically, all the Grove connectors are wired the same: Signal 1, signal 2, power, ground.

Wire colors on standard Grove cables are always the same. (See Figure 2-5.)

- Pin 1: Yellow (for example, SCL on I2C Grove connectors)
- Pin 2: White (for example, SDA on I2C Grove connectors)
- Pin 3: Red (VCC on all Grove connectors)
- Pin 4: Black (GND on all Grove connectors)

![](img/dcee1ad8be3cf272156328b546ca6285_509_0.png)

FIGURE 2-5: 5cm-long Grove cables.
