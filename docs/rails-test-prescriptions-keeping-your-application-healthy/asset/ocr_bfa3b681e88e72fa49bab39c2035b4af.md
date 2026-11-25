will create the parallel database instances for you. Then running `rake specjour` or `rake specjour:cucumber` should start the specjour system searching for available workers on the network. You can have specjour running as a manager on the same machine if you just want the parallel tests feature, and not the searching the network feature. You can also limit specjour to a particular number of CPUs or to only accept requests from specific projects.

If you need more complex network behavior, take a look at Hydra, http://github.com/ngauthier/hydra/wiki, which allows for more flexibility.

A slow test suite destroys TDD by making it harder to run the tests with the frequency that good TDD process requires. Although there are no one-size-fits-all solutions to performance issues, in application code or in testing, the options described in this chapter should give you a good start in diagnosing and taking steps to improve the performance of your tests.

# 19.6 And in the End...

I've tried to present the most current, flexible, and powerful tools and practices for Test-Driven Development. It's been about ten years since I first used JUnit for TDD, and there's no other single tool or innovation I've come upon that has improved the quality of my code and the quality of the time I spend developing.

Tools in this part of the world change fast, and I'm sure that by the time you read this, parts of the books seem out-of-date at best and primitive at worst. If only I could predict which parts...I hope that you will find some core principles here that will be valuable no matter what kinds of applications you build or what kinds of tools are created. Take small steps, write the code first, and let the code and tests feed back on each other frequently.

Now, go out and test something.