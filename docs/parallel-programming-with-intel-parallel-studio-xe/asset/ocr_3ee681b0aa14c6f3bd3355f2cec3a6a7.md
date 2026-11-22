# INTEL PARALLEL ADVISOR

Intel Parallel Advisor provides a methodology for modeling parallelism in code. The five-step model provides an implementation-neutral means of modeling parallelism in an application under development. Advisor guides the programmer through each step of the model without the need to commit to a particular parallel program implementation until the last step of the modeling.

# The Advisor Workflow

Intel Parallel Advisor guides you through a series of steps to help you experiment with adding parallelism to your code (see Figure 2-1). In practice, programmers usually step back and forth between some of the steps until they have achieved good results. You can launch each step from the Advisor Workflow tab (in the Solution Explorer) or from the Advisor toolbar/menus.

![](bbox=[0.085, 0.36, 0.62, 0.44])

FIGURE 2-1: The five-step Advisor workflow

# Surveying the Site

The first step in the Advisor workflow is surveying the site to find any hotspots — that is, code with significant CPU activity within the application. Once the survey is run, Advisor reports on screen how much time has been spent executing each part of the program. The amount of time of each function call and loop is displayed in the Survey Report. In Figure 2-2 the recursive call to setQueen() is identified as the main hotspot.

![](bbox=[0.085, 0.61, 0.88, 0.91])

FIGURE 2-2: A Survey Report in Advisor