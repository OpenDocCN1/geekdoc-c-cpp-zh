![](bbox=[0.153, 0.092, 0.822, 0.539])

15-2. Quiz Ninja

Although we haven't changed the functionality of the quiz game in this chapter, we have created a modular structure and separated the source files from the files that are deployed. If this project was to be deployed in public, then only the files in the dist directory would actually be distributed. The files in the src directory would only be used for development.

This makes the code easier to maintain in the future, as well as ensuring that the distributed code uses the optimal file size and works in a large number of browsers. These are both important tasks to consider when writing JavaScript that will be deployed to a server.

# Chapter Summary