
Disadvantage: We need automation to achieve this principle and for that we need to invest in scripting which will increase the cost when the environment changes happen.

Recommendation: Always check whether the selected automated system is easy to set up and highly customizable for automation and it can quickly adapt to the changes in the infrastructure.

Principle 5: Testing in clone environment: This principle focuses on maintaining quality of the software from early stage of development. CI should be able to test code in a pre-production environment which should be scalable.

Practice Reality: Most organizations maintain a pre-production environment and it adds some extra cost. Although we do not need exactly the same hardware or realistic load conditions to simulate a pre-production environment, maintaining a pre-production environment does require manual effort and resources.

Disadvantage: Cost and efforts with no 100% promise of success in production.

Recommendation: It is not possible to create an exact production environment for development and testing lifecycle. CI should be able to support the deployment of complex environments easily. Make sure you are ready to create a VM close to production on the go without putting too much effort. Plan ahead and make this ability ready.

Principle 6: Make it easy to get the latest deliverable: Build should be easily and quickly available to stakeholders and QA teams. Early testing should be done on latest builds.

Practice Reality: In modern development this is done easily. Builds can be easily pushed to the artifact repository. Nonetheless, when a build fails, everyone stops and fixes that build. Red flags bring the entire development team to a screeching hold [7], [8].

Recommendation: When we encounter a build fail, there should be a synchronization to fix that build while continuing to development. Making deliverable easy to get will not solve the problem of “development pause.” Instead, we need strong parallel development and testing strategy for higher productivity.

Principle 7: Build transparency: A build failure should be trackable enough so that we can point out where, who and when the change is made. Tracking should be accessible to the respective teams.

Practice Reality: Most complex and important tests are done manually. The manual tests make that build out of the automated feedback loop. The QA team responsible for testing then needs to notify the result to the development team.

Recommendation: Try to collaborate separate testing with the CI loop, even manual testing should be reported back to CI regarding the result. This will allow the development team to get feedback easily from a single point of contact.

## IV. PROPOSED CI PRINCIPLE MODIFICATIONS

We summarize our proposed CI principle modifications in the following table.

## Traditional Vs. Modified Principles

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

## V. LESSONS LEARNED AND DISCUSSIONS

### A. Experiments

We have considered CI systems and their implementation from global service companies and several banking software departments. We also set up and ran CI Lab for education and training purpose at California State University, Fullerton. Based on our direct observations on some global service organizations and our own CI Lab setup, we generalize common problems and made our recommendations. We also found that some non-ideal CI setups that follow our proposed recommendations, work satisfactorily for a given requirement.

### B. Software configuration management (SCM) Strategy

We are in the process of implementing a complete CI solution where testing pause will not be an issue and it enforces the parallel and smooth development without stopping for one particular build [9]. We have implemented all our recommendations in our CI Lab.

We have implemented hierarchical structures of the code repository (Stream/ Branch / Trunk) where code is automatically transferred from development to maintenance to integration stream.

Here we build code separately and find the exact module for defect. The only responsible development team will work on correction and other teams can proceed forward. The goal is that we can eventually build corrected code and maintain versions at top level and consider only that build result for calculating build health.

| | Integration Stream 1 | System Testing Team | | |
|---|---|---|---|---|
| Maint Stream 1 | Maint Stream 2 | QA Teams | | |
| Dev Stream 1 | Dev Stream 2 | Dev Stream 3 | Dev Stream 4 | Development Teams |

For SCM strategy and CI jobs we need planning. This plan needs to be feasible and should support scalability for new streams and CI jobs.

It is always a good idea to maintain this hierarchy in such a way that it supports only one product line. The logic behind this recommendation focuses on keeping branching separate and achieving easy tracking and maintaining.

### C. Tool Selections

Choosing a tool seems straightforward. We check a) compatibility with software technology we are building, b) which SCM system or tools we are using and c) platform support. In addition, one also needs to consider technical feasibility between the tools and our policies and environment. For example, we ask the following questions: Are we sure about the compatibility with the practice that we are following? Are we just adopting to the tool's policies and change our practice method accordingly? Have we decided on keeping the existing practice through tools? Which tool can enforce agile naturally? Which configuration speeds up our existing development environment? How much time do we need to train our stakeholders? Asking these questions before making your decision will surely help.

### D. Rules to follow while using this system

- Set the priorities of the development environment's requirements
- Match Principles to the needs of the environment
- List high priority principles for your environment
- Try to achieve the suggested recommendation for high priority principles.
- These principles and recommendations are the guidelines and there is no need to force them to match the environment as we all know that it's an art of engineering.

### E. Case studies

We have studied market's pioneers in this field such as Facebook release process, Google release cycle and Netflix API deployment. All pioneers are doing extremely well, i.e. development of quality product in a cost and time effective way. Our study showed that all cases are congruent to the recommendations proposed in this paper.

#### Facebook Release process

(The number in the brace [] is our proposed CI principle)

Strong culture of development and release process, e.g. “Friday Small, Daily Push” that fits into the proposed [RE 1]. Keep synch with other teams as you are not the only one who is pushing code live [RE 7]. Maintaining build transparency follows [RE 2, 3, 4]. One example is that 23 Facebook front-end teams know where each team is working and which team is deploying what. Each developer is aware of the fact that his/her code is getting tested on a daily basis. Well defined preproduction environment in which developers and testers can access and test upcoming flavor of Facebook [RE 5]. Testing of actual binary instead of relying on artifacts from the CI server [RE 6].

![](img/c6b1bfa9df48bd78e0ae00d345623c12_204_0.png)

#### Continuous delivery at Google

Every day the team receives feedback from CI server. On Friday they don't release any new changes, but make sure whether all checkouts are proper or not. Every Monday they complete one release cycle. Google is doing its best in this practice due to a modular approach of development. Strong Integration infrastructure makes it possible for google to develop features separately. Each change is like plugin device one can add and remove without affecting the entire product. They maintain optimization separately and in parallel to the development, but behind one release cycle. So every week Googles product is getting better and updated. In a worst case, when Google wants to roll back, it is just a matter of few changes. A rollback simply means pointing server to the previous optimum step i.e. one release behind (five days back). In our opinion the above real-world case studies provide good indications that the proposed CI principles are on the right track.

![](img/c6b1bfa9df48bd78e0ae00d345623c12_204_1.png)

## REFERENCES

- [1] T. Bruckhaus, N.H. Madhavii, I. Janssen, and J. Henshaw, "The Impact of Tools on Software Productivity", IEEE Software, vol. 13, no.5, Sep. 1996, pp. 29–38
- [2] M. Fowler and M. Foemmel. Continuous Integration. http://www.thoughtworks.com/ContinuousIntegration.pdf, 2006.
- [3] https://wiki.mozilla.org/Bugzilla:Home Page
- [4] M. Fowler and M. Foemmel, “Continuous Integration”, Online: http://martinfowler.com/articles/continuousIntegration.html.
- [5] https://en.wikipedia.org/wiki/Jenkins_(software)
- [6] Wikipedia, “Comparison of continuous integration software,” Wikipedia, 2016. [Online]. Available: https://en.wikipedia.org/wiki/Comparison_of_continuous_integration_software. [Accessed 2016].
- [7] P.M. Duvall, Continuous Integration: Improving Software Quality and Reducing Risk, Addison-Wesley, Boston, USA, 2007.
- [8] R. W. Ade Miller, "A Hundred Days of Continuous Integration," Agile Conference, Microsoft Corp, 2008.
- [9] E. H. Kim, N. Corp., J. C. Na and S. M. Ryoo, "Test Automation Framework for Implementing Continuous Integration," IEEE, April 2009.
