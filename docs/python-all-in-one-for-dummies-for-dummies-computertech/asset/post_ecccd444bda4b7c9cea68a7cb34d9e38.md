
![](img/dcee1ad8be3cf272156328b546ca6285_547_0.png)

FIGURE 3-16: The initial screen of the Blynk app.

![](img/dcee1ad8be3cf272156328b546ca6285_547_1.png)

FIGURE 3-17: The authentication token in the MyTemperature app project settings.

## The modified temperatureTest.py software for the Blynk app

To modify the software to support the Blynk app, follow these steps:

- 1. Create a directory in your main directory by entering the following:

```
cd
mkdir myTemperature
cd myTemperature
```

Now you are in the myTemperature directory.

- 2. Before looking at the Python code for reading and then "Blinking" your temperature, install the library on the Raspberry Pi. You do this by "cloning" the library located up at github.com by using the following command in your terminal window:

```
git clone https://github.com/switchdoclabs/SDL_PI_HDC1080_Python3.git
```

- 3. Enter the code below into a file named myTemperature.py using nano or your favorite editor.

```
#!/usr/bin/env python3

#imports

import sys

sys.path.append( '../../SDL_PI_HDC1080_Python3' )

import time
import SDL_PI_HDC1080

import requests
import json

BLYNK_URL = 'http://blynk-cloud.com/'
BLYNK_AUTH = "xxxx"

# Main Program
print
print ("---")

print ("Read Temperature and Humidity from HDC1080 using I2C bus and send
to Blynk ")
print ("")

hdc1080 = SDL_PI_HDC1080.SDL_PI_HDC1080()

def blynkUpdate(temperature, humidity):
    print ("Updating Blynk")
    ...

    try:

        put_headers={"Content-Type": "application/json"}
        val = temperature
        put_body = json.dumps([{"0.0.f": format(val)}])
        r = requests.put(BLYNK_URL+BLYNK_AUTH+"/update/V0", data=put_body,
        headers=put_headers)

        put_headers={"Content-Type": "application/json"}
        val = humidity
        put_body = json.dumps([{"0.0.f": format(val)}])
        r = requests.put(BLYNK_URL+BLYNK_AUTH+"/update/V1", data=put_body,
        headers=put_headers)

        put_headers={"Content-Type": "application/json"}
        val = time.strftime("%Y-%m-%d %H:%M:%S")
        put_body = json.dumps([val])
        r = requests.put(BLYNK_URL+BLYNK_AUTH+"/update/V2", data=put_body,
        headers=put_headers)

        return 1

    except Exception as e:
        print ("exception in updateBlynk")
        print (e)
        return 0

while True:

    temperature = hdc1080.readTemperature()
    humidity = hdc1080.readHumidity()

    print ("....................")
    print ("Temperature = %3.1f C " % hdc1080.readTemperature())
    print ("Humidity = %3.1f %% \t" % hdc1080.readHumidity())
    print ("---------------------------------")
    blynkUpdate(temperature, humidity)
    time.sleep(3.0)
```

This code updates your Blynk app every three seconds.

If you update your Blynk app more than once a second, you may be disconnected from the server. Try to keep your request sends to less than ten values per second to be a good Blynk citizen.

- 4. The last thing you need to do before you run the code is to replace the “xxx” with your Blynk authorization code, which will look something like this: 445730794c1c4c8ea7852a31555f44444.

Before:

```
BLYNK_AUTH = 'xxx'
```

After:

```
BLYNK_AUTH = '445730794c1c4c8ea7852a31555f44444'
```

Note: You must use the authorization code you received by email (or by cutting and pasting from the app) otherwise, you will not connect to your app. The example code shown here will not work.

## Breaking down the code

This code is very similar to the HDC1080 code from earlier in this chapter with the exception of the blynkUpdate code.

```
def blynkUpdate(temperature, humidity):
    print ('Updating Blynk')
    try:
```

Why do we have a ‘try’ here? Because sometimes the requests library will throw an error if the Internet is being funky.

Next, we set up the required http header for the requests library:

```
put_headers={"Content-Type": "application/json"}
```

### THE REQUESTS LIBRARY

The python requests library is one of most useful libraries for communicating across the Internet using http requests.

It is designed to be used by humans to interact with http requests without exposing the complexity of the requests. Very Pythonic.

The requests library allows you to send HTTP/1.1 requests using Python. It also allows you to access the response data of the requests using Python.

The following code sets the number of digits to the right of the decimal point to 1 so we won’t have long numbers of relatively meaningless digits because of the accuracy of the HDC1080:

```
val = temperature
put_body = json.dumps([{"0:0.1f".format(val)}])
```

The following code does the actual transfer of the data to the Blynk server in the form of an http request:

```
r = requests.put(BLYNK_URL+BLYNK_AUTH+"/update/V0", data=put_body,
headers=put_headers)
```

Here we print out any exception to the terminal screen. This also helps you figure out if you have set the Blynk authentication code incorrectly:

```
except Exception as e:
    print ("exception in updateBlynk")
    print (e)
    return 0
```

Next, let’s run the program:

```
sudo python3 myTemperature.py
```

You will see this type of output on your terminal screen:

```
Temperature = 22.6 C
Humidity = 36.8 %
```

```
Updating Blynk
Temperature = 22.5 C
Humidity = 36.6 %
Updating Blynk
```

Hit the Run key at the top-right of your Blynk app on the phone, and then watch your data start to come in. If you don't get data in a few seconds, check your authentication code and make sure you have started your app by hitting the Start button in the upper-right corner of the app.

Your results should look like Figure 3-18.

![](img/dcee1ad8be3cf272156328b546ca6285_552_0.png)

FIGURE 3-18: The MyTemperature app's Live view.

Note that the Live display on the graph can look a little funky, but your other displays will start filling in and looking really good.

### Where to Go from Here

In this chapter, you have learned a lot about how to connect to the real world Python on your Raspberry Pi. We suggest these other interesting things to do, building upon your new expertise:

- >> Add more I2C sensors to your Raspberry Pi. There are hundreds of them.
- >> Try adding some digital sensors to your Pi, like PIR detectors to detect warm bodies like humans in front of your Pi.
- >> Add an I2C compass and accelerometer to your Pi.
- >> Build larger and more complex dashboards and show off your project with your friend (yes, you can do this by sharing your authentication code with your friends).
- >> Add a motor to make things move. Oh wait, we are doing that in the next chapter!

## Chapter 4
Making Things Move with Python

Making things move around with Python is undeniably cool. With motors, physical computing goes to a whole new level.

Robots, microwaves, refrigerators, and electric cars all use electric motors to move around, blow air, pump coolant, and take you 60mph wherever you want to go. Electric motors are everywhere!

At its simplest, an electric motor is a machine that converts electrical energy into mechanical energy. In this chapter, we talk about DC (direct current) motors. Direct current is a single fixed voltage, like 9V or 5V or 3.3V. Alternating current (AC), on the other hand, is what you get out of your house outlets.

Interestingly, electric motors consume more than half of the electric energy produced in the United States.

### Exploring Electric Motors

An electric motor is all about magnetism. All motors use magnets to create motion. All magnets have a north and a south pole. North to north and south to south repel each other whereas north and south attract. Clever people have figured out how to use this fact to create motion. We are all familiar with permanent magnets, like the ones you use to hang things on the front of your refrigerator. However, you can also create magnets by running a current around a coiled wire, which creates a magnetic field. By periodically reversing the current through this electromagnet, you can create force, which then becomes motion. There are many ways to build motors, but this is the fundamental basis of all of them.

In this chapter, we are going to talk about three common types of motors used in small projects and robots. They are:

- >> Small DC motors
- >> Servo motors
- >> Stepper motors

### Small DC motors

A DC motor has two wires, power and ground. When you supply power (putting 5V on the power line, for example), the motor will start spinning. Reverse the power and ground wires, and the motor will spin in the opposite direction. You control the speed of a DC motor by using pulse width modulation (PWM), a technique that we saw in Chapter 1 of this minibook for controlling the brightness of an LED. If the power is cycled at 50 percent (half on/half off) then the motor will spin at one-half the speed. These DC motors are inexpensive and great for driving wheels. Sometimes you will put an “encoder” on the motor shaft so you read into a computer how far the shaft has turned, giving the computer some feedback that can be useful.

Use a DC motor anytime you want something to be spun at a RPM (revolutions per minute), such as a fan or a car wheel. (See Figure 4-1.)
