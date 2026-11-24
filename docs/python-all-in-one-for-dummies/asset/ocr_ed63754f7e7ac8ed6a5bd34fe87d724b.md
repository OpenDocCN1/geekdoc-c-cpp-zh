Here git clone does the git repository and copies it to your Raspberry Pi.
If you enter ls in the Terminal pane, you see the following output:

```
pi@RP13:~ $ ls
SDL_Pi_HDC1080_Python3
pi@RP13:~ $ ./I2CTemperature
$
```

# 3. Using nano (or your favorite text editor), create a file, name it temperatureTest.py, and enter the following code:

```
import sys

sys.path.append('./SDL_Pi_HDC1080_Python3')

import time
import SDL_Pi_HDC1080

# Main Program
print("")
print("")
print("Read Temperature and Humidity from HDC1080 using I2C bus ")
print("")
print("")

hdc1080 = SDL_Pi_HDC1080.SDL_Pi_HDC1080()

while True:
    print("---------------------------------------")
    print("Temperature = %3.1f C" % hdc1080.readTemperature())
    print("Humidity = %3.1f %%" % hdc1080.readHumidity())
    print("---------------------------------------")

    time.sleep(3.0)
```

# 4. Run the code by typing the following:

```
sudo python3 temperatureTest.py
```

You should see the following output, with new temperature and humidity readings every three seconds:

```
Read Temperature and Humidity from HDC1080 using I2C bus
---------------------------------------
Temperature = 24.2 C
```