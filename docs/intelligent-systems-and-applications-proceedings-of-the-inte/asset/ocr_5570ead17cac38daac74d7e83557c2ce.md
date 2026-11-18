# 2.5 Gradient Descent (GD)

Gradient Descent (GD) [7] is a first-order optimization algorithm, it can be suitable for real time processing. To find the optimal solution of a function using GD, one takes steps proportional to the negative of the gradient (or of the approximate gradient) of the function at the current point.

At the last part of our LDA classifier, we sum the Probability score of left or right from five bands of prior tuned architecture to get respectively summation probability score of left/right condition. For Personalized Architecture, we do the same summation again to get another Summation Probability of Left or Right. Then we apply GD to obtain the optimal solution based on probability fusion function to get the final decision. Fig. 3 shows the integration of sub-CSP and LDA. Through this we can find a proper weight for each subject.

![](bbox=[0.125, 0.335, 0.9, 0.695])

# 3. Results and Discussions

In this part we will show the classification accuracy comparison between this work and previous one. In the old architecture, we simply added the Personal New Source Data into Prior Tuned Data to do filtering, SBCSP, and LDA to get the output of right/left probability. To compare with the new architecture, we use 10 subjects' EEG data to generate the Prior Tuned Architecture for the two classifier, and applying both to test 4 randomly chosen subjects. The generation of this Prior Tuned Architecture took one