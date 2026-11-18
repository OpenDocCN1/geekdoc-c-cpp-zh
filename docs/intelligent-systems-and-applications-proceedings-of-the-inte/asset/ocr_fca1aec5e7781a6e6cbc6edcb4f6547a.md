Combining all the three fitness functions together, we can define a multi-objective fitness function as the weighted summation of the first three fitness function:
Fitness(i) = W1 x Sn + W2 x An + W3 x 100 / Oh (4)

# 4. Experiments

# 4.1 Experiment 1: Single objective evolution on our quadrupedal robot

Here we compare GA with our 3 different BRMAs. The speed that the robot can achieve is shown in Fig. 6. We find that BRMA with Op2 converges faster than GA and converges at a higher speed.

![](bbox=[0.15, 0.26, 0.88, 0.45])

Fig. 6. Single objective evolution, population size 3, iteration 200

# 4.1.1 Single objective evolution on our multi-joint quadrupedal robot

Here we compared GA with our 3 different BRMAs. The speed that the multi-joint quadrupedal robot can achieve is shown in Fig. 7. We find that BRMA with Op2 converges faster than GA and converges at a higher speed. The experimental result is similar to that in Fig. 6. Note that with more joints multi-joint quadrupedal robot is higher than the original quadrupedal robot and has a higher speed.

![](bbox=[0.15, 0.59, 0.88, 0.78])

Fig. 7. Single objective evolution, population size 3, iteration 200

# 4.1.2 Single objective evolution on our partially breakdown quadrupedal robot

Here we test the same evolutionary algorithms on a partially broken-down quadrupedal robot, that is, one motor is dysfunction. Traditional robots will not move