# # Testing and Integration

At this point, you have developed your software in the sense that the individual modules compile and seem to be correct. The system itself might compile successfully, link with all necessary libraries to produce an executable file, and might even have produced some correct output. Even after these successes, there are some questions that should be asked about the software's condition at this point in its development:

+   - Would you be willing to release the software now, knowing that the software performing its functions correctly will determine your or your organization's economic future?
+   - What is the justification for your answer to the previous question?
+   - If you are not willing to release the software as it currently stands, what procedures would you take to improve the software's correctness?
+   - How much would the procedures cost to improve the software's quality?
+   - How long should the additional testing take?
+   - When should testing stop? In particular, is there a point beyond which further testing will not improve the software's quality enough to make it economically feasible?
+   - What can be done to ensure that changes made to parts of the software during its testing do not cause problems in other portions that have already been tested?
+   - How would your answers to any of the preceding questions change if you knew that the software was to be used in some safety-critical application where human life was at stake?
+   - How should sequences of input commands and expected interactions be combined into a test script in order to aid in showing the software's response? How many test scripts are needed?