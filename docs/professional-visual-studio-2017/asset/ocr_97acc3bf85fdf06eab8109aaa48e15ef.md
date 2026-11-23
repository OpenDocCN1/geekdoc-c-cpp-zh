![](bbox=[0.12, 0.09, 0.88, 0.4])

# FIGURE 35-2

You can notice that the file is divided into three main elements:

+   - **Product:** This section describes the fundamental information about the installation. This includes the manufacturer, the components that are to be included, the media that is to be used, and other details used to create the MSI or MSM file.
+   - **Directory Fragment:** This section describes the layout of the folders placed onto the target machine. You might notice that the default appears to be organized in a hierarchical manner. This is not a coincidence but a function of the declarative nature of WiX. The hierarchy in this fragment represents the hierarchy of the directory created on the target file system.
+   - **Component Group Fragment:** This section describes the features to be installed. The component group defines the files that make up a feature. Through a yet-to-be-seen fragment, the files in the component group are mapped onto the directory structure. And in the Product fragment, the component groups that make up the product are identified.

To start, consider the `Product` element. As already mentioned, this element describes the piece of software being installed. In the `Product`