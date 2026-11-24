![](bbox=[0.206, 0.056, 0.646, 0.365])

FIGURE 4-9: The SG90 micro servo with wires.

![](bbox=[0.206, 0.39, 0.646, 0.65])

FIGURE 4-10: Grove male-to-pin-to-Grove-connector patch cable.

# HOW MUCH CURRENT CAN THE RASPBERRY PI SUPPLY TO THE 5V PINS?

Unfortunately, there isn't a simple answer to this question, because it depends on what you have connected to the Raspberry Pi 3 and what kind of a USB power supply you are using. 250mA is a pretty good number for a rule of thumb, but if you have a beefy 5V USB power supply (say 2.5A) you can go a lot higher: up to 1000mA or more. The Raspberry Pi 3 has a 2.5A fuse on the 5V power supply. It is a resettable fuse so if you pop it, just let it cool down and it will work again. Very good if you make a mistake.