there is for volatility within the system. This is exactly the case we have with agile development programs/projects. However, the uncertainty here is not the uncertainty of requirements change, but the uncertainty of increase in Entropy of certain factors that drive the efficiency of agile development teams [7]. In particular we are talking about the uncertainty of teams (moving people between teams or bringing new people into teams) and the uncertainty that can be measured in the software defect volatility.

Earlier, we discussed the problems associated with changing out Sprint team members during the agile development program/project. This volatility of team members disrupts the agile development process and introduces uncertainty (or entropy) into the development efforts. In order to adequately measure the effectiveness and productivity of agile development, the Entropy of Team Volatility (ETV) must be a factor in the Agile Earned Value metrics. We will let X be a random variable that describes the probability of a change in team members across one or more agile teams, where the probability of team member volatility increases with the number of people in each team and increases with the number of teams. As the team size and the number of teams increases the probability of a change of one or more personnel increases also. We will assign an exponential random variable to the probability that there will be personnel changes, given a number of teams and number of personnel/team. Also, since removing a team member means adding a new team member, and changing out personnel from teams means moving at least two people (or an even number of personnel), for n number of changes there are 2n people changed. Therefore the uncertainty (or entropy) equation becomes:

p(X) = \(\lambda e^{-\lambda X}\), where X = ln(\(\sum_{i=1}^{n(\#teams)} size(team_i)\))

# 6.1 Volatility of Software Defects

Volatility of software defects is a measure of whether the software defects are decreasing over time, given that over time, as the developers become more familiar with the teams overall system being developed and how all the services play together, and become more comfortable with the teams and team environment. For a given set of capabilities within each successive Sprint, if the complexity between the Sprints is normalized, one would expect the software defects to be decreasing. An increase in the normalized software defects over successive Sprints is increasing, this indicates volatility or Entropy in the development process and must be measured and remedies determined and put into place across the Sprint teams [25].

The Software Defect Entropy is determined and measured, based on the first Sprint, setting the complexity factor for

the first Sprint equal to 1. Then the complexity of each successive Sprint is measured against the first Sprint and a complexity factor determined. Based on the software defects Sprint i, the Software Defect Factor for Sprint i is:

```
SDF<sub>i</sub> = # defects <sub>i</sub>
SDF<sub>i</sub> = # defects <sub>i</sub> * normalized complexity factor<sub>i</sub>, i > 1
```

If SDF<sub>i+1</sub> > SDF<sub>i</sub> it indicates Entropy has been introduced into the software development process and the causes must be determined and adjudicated in order to get the agile development effort back on track. The total Software Defect Entropy (SDE) across the agile development project is then measured, where we compute the change in normalized defects/Sprint team across each Sprint, or:

```
SDE = \(\sum_{i=1}^{m} \sum_{j=1}^{n} SDF_{i,j}\),
where m = #Sprints and n = #teams.
```

# 7. Discussion

Adjusting Earned Value metrics for agile development will be a long paradigm shifting exercise for managers and may take time to get the Agile Manager use to different types of metrics and measures than they have been used to. The emphasis with agile development needs to be on measuring the agile process, and results (working code), not antiquated measures like SLOC. Only when we embrace measures that are effective for agile development will the Agile Manager be able to truly understand the dynamics and issues with their agile development programs/projects. Having dealt with most of the issues surrounding the management of agile development, we move on to a subject that has been getting much more visibility in the last few years, and that is the subject of inclusiveness and diversity as part of the overall team dynamics for agile development.

# References

+   1. Abba, W. 2000. How Earned Value Got to Prime Time: A Short Look Back and a Glance Ahead. PMI College of Performance Management (www.pmi-cpm.org).
+   2. Abran, A., Ormandjeva, O., and Abu Talib, M. 2001. Information-Theory-Based Functional Complexity Measurement and Function Size with COSMIC-FFP. Université du Québec a Montréal.
+   3. Allen, G. 2012. Herding Cats: Issues with Deploying Earned Value Management. http://zo-d.com/blog/archives/project-management-on-the-web/pm-web-001-glen-b-alleman-herding-cats.html.
+   4. Beck, C., and Friedrich, A. 1993. Thermodynamics of Chaotic Systems: an Introduction. Cambridge University Press. ISBN 0521433673.