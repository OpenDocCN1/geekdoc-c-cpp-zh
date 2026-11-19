There was no ethical issue, because product specification and documentation made it clear at the time that C++ templates were not included in the first release. However, there would have been serious ethical concerns if it had been claimed that templates were available in that release!

# 6.16 CASE STUDY IN TESTING AND INTEGRATION IN AGILE DEVELOPMENT

As we saw in our discussion of our agile development case study in Chapter 5, Section 5.10, testing in the agile development process is intertwined with the coding process. Recall that a considerable portion of source code in an agile process may be used to interface between large-scale software components, COTS products, or even entire subsystems.

Untested code is of little use. Source code is tested within test harnesses and much of the testing process is automated in order to make the process as efficient as possible.

Based on what we have described as the “learning” of the agile development team on successive projects, we would expect a decrease in testing time as the team gained more experience. (We reject the possibility that testing time is reduced because the team was tired of testing.)

Figure 6.14 shows the pattern of improvement of the testing process using agile methods. The later projects, largely developed after the team became more adept at employing agile development processes, are shown at the right-hand side of the graph. Note that the graph shown in Figure 6.14 includes both internal and external testing, with the percentage of total testing that is internal also decreasing over time. As before, the term internal refers to the time period before any version of the software had been released, and external refers to the period after at least one version of the software has been released.

It is appropriate at this point in the discussion of our agile development case study to summarize the major lessons learned. Of course, as is always the situation with case studies, the experiences of this particular team in this particular collection of projects in this particular application domain may not be universal, but they do provide a guideline.

![](bbox=[0.253, 0.653, 0.646, 0.851])

FIGURE 6.14 Decreasing time to test the system as a function of the team's increased experience in the use of agile methods.