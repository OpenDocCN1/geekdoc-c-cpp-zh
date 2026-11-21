# Working with Bundles

OSGi is all about modularity. And the unit of modularity in OSGi is a bundle. As we've already discussed, OSGi bundles are little more than good old-fashioned JAR files with a little bit of extra information in their manifests.

We've already created a few simple bundles. But now we're ready to turn it up a notch and develop a few more realistic bundles that will come together to form the Dude, Where's My JAR? application.

In this chapter we're going to create the first bundle for the application. It will be a simple bundle that exports only a single package and does not publish or consume any services. Even though it's simple, we'll face several interesting problems, including how to deal with dependencies on third-party JAR files that aren't OSGi-ready.

# 4.1 Creating the Domain Bundle

In the previous chapter, we used Pax Construct's pax-create-project script to create a top-level project for our application. Now we'll use the pax-create-bundle script to generate a bundle subproject to carry the domain objects in the application. From within the dwm| project directory, execute pax-create-bundle. 1

1. For readability, I'm using a Unix shell trick to break long lines by ending them with a backslash (\). The question mark (?) on the subsequent lines indicates that the lines are continuations of the previous line. If you're on Windows (or if you just want to), you can type the command and its arguments in a single line. If you choose to use this trick, you must type the backslash, but the Unix shell will provide the question mark.