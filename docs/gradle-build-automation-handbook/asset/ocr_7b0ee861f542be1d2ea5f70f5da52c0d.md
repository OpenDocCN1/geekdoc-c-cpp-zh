![](bbox=[0.292, 0.093, 0.746, 0.523])

Figure 3.5: GWT Gradle Project Wizard

In this step is necessary to unmark the Google App Engine check because we don't need to publish this example in the Google repositories and to verify that the sample code generation is checked. After that, we have a valid GWT project to build and run with Gradle.

But first, we need to test that the project runs on Super Dev Mode.

# What is GWT Super Dev Mode?

To run a GWT Application on a Web Explorer, we need to install a gwt plugin for older versions like Firefox 24 or Chrome 21, but if we use this upgraded mode, we can run a GWT application without the annoying plugin. Be aware that the Super Dev Mode is only available GWT 2.5+