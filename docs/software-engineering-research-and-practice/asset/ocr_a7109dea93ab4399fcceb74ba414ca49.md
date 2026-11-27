# Traditional Vs. Modified Principles

| Traditional Principles | Modified Principles |
|---|---|
| 1. Maintain a code repository | [RE1] maintain repository which supports the development strategy, for example, short release cycle. |
| 2. Automate the build | [RE2] Automate build as well as deployment |
| 3. Make the build self-testing | [RE3] Make the build self-testing and prioritized for different stages |
| 4. Everyone commits to the baseline every day | [RE4] Recent changes should be built quickly and transparent |
| 5. Every commit (to baseline) should be built | |
| 6. Keep the build fast | |
| 7. Test in a clone of the production environment | [RE5] Ready integration to production environment replica |
| 8. Make it easy to get the latest deliverables | [RE6] Automation to get the deliverable at the proper location |
| 9. Everyone can see the results of the latest build | (merged in other proposed principles) |
| 10. Automate deployment | |

# V. LESSONS LEARNED AND DISCUSSIONS

# A. Experiments

We have considered CI systems and their implementation from global service companies and several banking software departments. We also setup up and ran CI Lab for education and training purpose at California state university, Fullerton. Based on our direct observations on some global service organizations and our own CI Lab setup, we generalize common problems and made our recommendations. We also found that some non-ideal CI setups that follow our proposed recommendations, work satisfactorily for a given requirement.

# B. Software configuration management (SCM) Strategy

We are in the process of implementing a complete CI solution where testing pause will not be an issue and it enforces the parallel and smooth development without stopping for one particular build [9]. We have implemented all our recommendations in our CI Lab.

We have implemented hierarchical structures of the code repository (Stream/ Branch / Trunk) where code is automatically transferred from development to maintenance to integration stream.

Here we build code separately and find the exact module for defect. The only responsible development team will work on correction and other teams can proceed forward. The goal is that we can eventually build corrected code and maintain versions at top level and consider only that build result for calculating build health.