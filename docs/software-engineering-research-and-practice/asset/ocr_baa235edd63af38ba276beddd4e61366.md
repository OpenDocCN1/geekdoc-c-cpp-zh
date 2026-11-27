integration. SCM tools are used to maintain software change history. Examples are Concurrent Versions System (CVS), Revision Control System (RCS), Subversion, Perforce and ClearCase. Issue tracking tools are software products that manage and maintain lists of issues. For example, Bugzilla is a web-based general-purpose bug tracking and testing tool originally developed and used by the Mozilla project [3]. CI tools promote the idea of integration early and often to avoid the so-called integration hell [4]. One popular open-source CI tool is Jenkins [5]. The CI process, sometimes called CI system, or simply CI, is adopted as part of extreme programming. In CI developers merge all their working copy to the centralized repository several times a day and expect system should automatically build and test the code. The original/traditional principles of CI are [6]:

+   1. Maintain a code repository
+   2. Automate the build
+   3. Make the build self-testing
+   4. Everyone commits to the baseline every day
+   5. Every commit (to baseline) should be built
+   6. Keep the build fast
+   7. Test in a clone of the production environment
+   8. Make it easy to get the latest deliverables
+   9. Everyone can see the results of the latest build
+   10. Automate deployment

# III. ANALYSIS of CI PRINCIPLES

Although the traditional principles of CI are easy to comprehend, in a real-world practice, it is hard to adopt every principle correctly.

After studying every principle and analyzing the practices that enforce these principles, we first come up with the pros and cons observations and then provide our recommendations. All our recommendations aim to improve maintainability as well as to increase robustness of the CI infrastructure.

# Principle 1: Maintain a code repository:

This principle says that the build should be done using latest checkouts without dependencies. Avoid Excessive branching i.e. code should be in mainline trunk and considered as current version

# Practice in reality:

Even very big organizations with plenty of resources, maintain only one repository for automatic builds, it is difficult to maintain all changes in one branch. As a result, the organization ends up maintaining multiple branches in one repository, which, in turns, increases the complexity and maintainability.

# Disadvantage:

We can't proceed with red builds from even one branch. During the time one team is fixing its build, we cause delay for other teams. Even with green builds we may end up delivering Releases that are unacceptable to customers. Customers may demand old build to be fixed first and discard new builds even if it is a successful build.

# Recommendation:

Branching is inevitable therefor we need a tool to support this kind of management. The challenge for branching is “merge-hell” where development and release code try to synchronize. To alleviate the branching proliferation in one code repository, we recommend a short release cycle. It will decrease the wait time and reduce the chances of unacceptable release.

# Principle 2: Automate Build and Deployment:

This principle dictates that