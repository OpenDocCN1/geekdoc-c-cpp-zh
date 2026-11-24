```
Continue straight =115.44cm
Continue straight =108.21cm
Continue straight =101.67cm
Continue straight = 95.67cm
Continue straight = 88.13cm
Continue straight = 79.85cm
Continue straight = 70.58cm
Continue straight = 63.99cm
Continue straight = 54.36cm
Continue straight = 44.65cm
Continue straight = 36.88cm
Continue straight = 28.32cm
Continue straight = 21.10cm
distance close enough so turn = 11.33cm
Turn Count = 1
Continue straight = 33.75cm
Continue straight = 26.12cm
distance close enough so turn = 18.28cm
Turn Count = 1
Continue straight = 40.51cm
Continue straight = 33.45cm
Continue straight = 24.73cm
distance close enough so turn = 14.83cm
Turn Count = 1
Continue straight = 35.72cm
Continue straight = 26.13cm
distance close enough so turn = 18.56cm
Turn Count = 1
Continue straight = 43.63cm
Continue straight = 37.74cm
Continue straight = 27.33cm
Continue straight = 84.61cm
```

In the video at https://youtu.be/UT_FJzbsRw, you can see the robot drive toward a wall, turn several times to find a way out, and then continue on.

# # A BETTER ROBOT BRAIN ARCHITECTURE

If you look at the robotBrain.py software from a software architectural perspective, the one thing jumps out. The main part of the program is a single while loop that polls the ultrasonic sensor and then does one thing at a time (moves, turns, and so on); then it polls it again. This polling and then moving leads to the somewhat jerky behavior of the robot (move a little, sense, move a little, sense, and so on). Although this architecture is the simplest we could use for our example, there are better, albeit more complicated,