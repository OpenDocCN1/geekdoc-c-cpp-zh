# The results

Save the program to a file called robotVision.py. Then, to get your machine to start looking for cats, run the program by typing the following:

```
sudo python3 robotVision.py
```

You should run this program on the Raspberry Pi GUI (either with a monitor or using VNC) so that you can see the small camera preview on the screen. It's more interesting to see what the robot is seeing.

Here are some results from our test setup (refer to Figure 4-5):

```
current_distance = 20.0648171990703
classifying image
single Prediction = [[ 0. 1.]]
Our Network has concluded that the file 'FrontView.jpg' is a Cat
100.00% Confidence Level
current_distance = 20.083064736382125
classifying image
single Prediction = [[ 1. 0.]]
Our Network has concluded that the file 'FrontView.jpg' is a Dog
100.00% Confidence Level
current_distance = 19.977887998657227
```

Overall, the results were pretty good. We found variations in recognition due to lighting, which wasn't a big surprise. Lighting is always a problem. However, the network consistently identified one picture as a dog that was actually a cat, as shown in Figure 4-6.

![](bbox=[0.255, 0.63, 0.735, 0.92])

FIGURE 4-6: The cat who is apparently a dog.