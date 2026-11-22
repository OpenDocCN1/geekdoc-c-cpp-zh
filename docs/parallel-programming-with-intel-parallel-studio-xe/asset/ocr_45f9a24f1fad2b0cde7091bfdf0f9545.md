![](bbox=[0.102, 0.112, 0.815, 0.438])

FIGURE 16-14: The time-line view of the wrapped application

# Is It Successful?

Well, sort of. The application displayed scalability, but the rate of change is much poorer than the previous attempt. And the editing effort required was moderate and required less effort than the previous two attempts.

Some more work needs to be done on this project. If the threading can be tuned so that it has a much punchier start and finish, the performance would improve.

# ACTIVITY 16-5: WRAPPING THE APPLICATION IN A C++ CLASS

In this activity you perform a system-wide analysis to see how well the programs are running on your machine. You can run this activity on Linux or Windows.

+   1. Navigate to the 16-5-WRAPEVERYTHING folder:
+   cd 16-5-WRAPEVERYTHING

+   2. Repeat steps 2 to 6 of Activity 16-1.

# Attempt Four: Using Cilk Plus Holders

One of the main concerns when adding a new feature to a piece of code is the amount of time it takes and the extent of the code changes. The less code has to be changed, the less likely the risk of introducing errors.

The Cilk Plus parallelization of the Dhrystone benchmark is a good example of where the simplicity of Cilk Plus can be combined with the powerfulness of the C++ language (such as templates and overloading) to add parallelism to legacy code with very few changes required in the original code.