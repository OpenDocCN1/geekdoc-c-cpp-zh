identified as a possible ladder candidate by this algorithm, but a lot of information on size and structure of this region can be gained. Specifically, the ladder length and width, rung length and width, and number of rungs can be identified. The partially obstructed ladder, even without any depth or perspective, is a close match (within 30%, 15%, 15%, 10%, and 0%, respectively) for this set of five structural features. It is therefore declared a match and added to the set of ladder regions during the recombination. This serves as the second expert decisioner in this example, and results in the correct identification of two ladder regions as shown in Figure 8.9d.

For conciseness, I have left out some further considerations for this image understating application. As one example, further expert decisioning may be required if there are no unobstructed ladder regions. Regardless, this section highlights the interplay between expert domain knowledge and the first-order Tessellation and Recombination pattern in the second-order meta-algorithmic pattern, Tessellation and Recombination with Expert Decisioner.

# 8.3.3 Biometrics

The field of biometrics is used to exemplify the deployment of the Single Engine with Required Precision second-order meta-algorithmic pattern, introduced in Section 6.3.5 and Figure 6.12. In this example, we desire to periodically establish the identity of a person using a computing system that includes at least one of the following: keyboard, microphone/audio input, and camera/video input. The system will also have one or more traditional “static” biometric systems—such as a fingerprint reader, voice prompt, or camera prompt—that can be used when the automatic biometric authentication fails.

The proposed system is shown in Figure 8.10. The required precision—that is, probability that the identity of the person is who the system identifies—is a function of a number of factors, including the following:

+   1. The effective sampling rate of the authentication. For example, if the system is authenticating the person every 5 s, the precision can be much lower than if authentication is performed every minute.
+   
+   2. The desired statistical level of security. The higher the statistical security required, the more the precision required, and the more likely the higher accuracy (and usually higher processing cost) biometrics must be performed.
+   
+   3. The difficulty of replicating or spoofing the measured behavior. If only timing between consecutive keyboard entries is used, for example, the odds of successfully imitating the behavior of another person are much higher than for voice imitation, which in turn is higher than facial appearance imitation.
+   
+   4. The odds of events corresponding to the behavior occurring during the sampling window. Smaller sampling windows, for example, are much less likely to have audio information.

In Figure 8.10, the generators are the engines for computing the following three dynamic biometrics: (1) keyboard kinetics, (2) voice recognition, and (3) facial recognition. For this meta-algorithmic pattern, the generators are considered of a certain criterion. The order of (1), (2), and (3) above is consistent with scaling by cost and mean processing time. The order would be inverted if, for example, overall accuracy or training maturity/robustness were the criterion.