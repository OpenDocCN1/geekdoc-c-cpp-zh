Copy the code into simpleFeedback.py and give it a try by executing sudo python3 simpleFeedback.py. Here are the printed results:

```
Simple Feedback Test
moving forward = 55.67cm
moving forward = 44.48cm
moving forward = 34.22cm
moving forward = 26.58cm
moving forward = 17.55cm
distance close enough = 9.67cm
moving forward = 66.64cm
moving forward = 34.25cm
moving forward = 36.58cm
moving forward = 29.27cm
moving forward = 21.67cm
moving forward = 21.98cm
moving forward = 13.55cm
distance close enough = 6.36cm
moving forward = 64.81cm
moving forward = 53.80cm
moving forward = 43.75cm
moving forward = 33.95cm
moving forward = 26.79cm
^CProgram Interrupted
program finished
```

And you can see the feedback video here: https://youtu.be/mzZIMxchSk4.

Play with this code. Try different things and different constants to get different results.

# # Making a Python Brain for Our Robot

Now we are going to create a simple self-driving car. In a sense, we are going to apply the results above to create an autonomous vehicle that is not very smart but illustrates the use of feedback in decision-making.

This Python brain we are writing is nothing more than a combination of our code for sensing the wall (from earlier in this chapter) and for generating a random walk based on the information. After running the code for a while, we saw where the robot would get stuck and added code to detect back out of stuck positions.