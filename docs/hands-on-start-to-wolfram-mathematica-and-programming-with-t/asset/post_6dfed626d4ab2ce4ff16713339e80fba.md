
When notebooks are saved as HTML, the HTML document mirrors the exact appearance of the Mathematica notebook. This means that visual effects, like the **In** and **Out** cell labels, will be present in the HTML version if they were present in the original notebook at the time it was saved. The previous example was saved and reopened in Mathematica to exclude the **In** and **Out** cell labels. In addition, if cell groups were expanded or collapsed, or if the input was unevaluated for graphics, this information will be excluded from the HTML version since the HTML output is a static snapshot of the notebook in its current form.

The options to share documents in this chapter are limited to what a typical Mathematica user can do with a desktop license or a Mathematica Online account. However, there are other Wolfram products, like webMathematica, that provide more specialized functionality for more intricate projects.

Mathematica supports saving notebooks as LaTeX, a markup language popular for technical and scientific papers and journal articles. When a notebook is saved as LaTeX, markup language source code is generated, including statements to include relevant libraries, depending on the formatting and content of the saved document. In addition, graphics are automatically saved as EPS files.

It is important to note that Mathematica does not include a LaTeX compiler, so the source code that is generated will need to be compiled with a different program in order to generate the final output as something like a PDF.

## Delivering Individual Graphics

If a mix of software packages is used for a certain project, it might be preferable to share only a specific graph or chart rather than an entire document. Mathematica's support for export makes it an excellent platform for creating high-quality graphics and sharing only specific graphics as images.

The easiest way to save a graphical result from Mathematica is to right-click, which will open a context menu that allows the output to be saved in a variety of formats.

![](img/60910083cb2403a38f4aea323205abb9_117_0.png)

Exporting is not covered in much detail here; you can read more about that in **Chapter 19: Importing and Exporting Data**.

A graphic that includes annotations from **Drawing Tools** can be exported with this same right-clicking method.

Although graphics are most commonly exported as individual elements, it is just one of several capabilities for exporting individual elements of a document. For example, you can also use the **TeXForm** command to take a mathematical expression and generate the markup language for it. This can be handy for generating something like a two-dimensional table layout, which can be much easier to create with Mathematica, compared to directly in TeX.

## Delivering Interactive Content with Computable Document Format (CDF)

Sharing static documents is a typical approach with many software packages, but Mathematica adds the unique capability of sharing notebooks that include live calculations and interactive elements. This means that viewers of a shared notebook can rerun calculations on their own and explore an idea in much more depth than what would be available in a static document.

Wolfram CDF Player is a free application that allows users to interact with notebooks that use the CDF file extension (.cdf).

![](img/60910083cb2403a38f4aea323205abb9_118_0.png)

Mathematica users can author materials, save them as CDF files and distribute those files. The recipients of those files can view and interact with mouse-driven controls, like sliders, after installing the free CDF Player. CDF technology allows Mathematica-based content to be shared with a larger audience, an audience that can actually interact with and drive results from a document—as opposed to sending static documents that can only be read.

Although the typical convention is to share CDF files (.cdf for use with the Wolfram CDF Player application, and to share notebook files (.nb) for use with Mathematica, both CDF and notebook files can be opened and edited in Mathematica.

In addition to saving the entire notebook in CDF format, a wizard is available to deploy CDF files. This deployment process gives greater control to the author in terms of locking down content and preventing editing, as well as options to change some appearance elements. CDFs can be deployed by clicking the File menu, opening the CDF Export submenu and choosing Standalone. The CDF deployment wizard has three steps for standalone documents that are designed to be viewed in Mathematica or CDF Player.

![](img/60910083cb2403a38f4aea323205abb9_119_0.png)

CDFs can also be posted within a website to make them easier to share with a large group. The CDF deployment wizard generates web-embeddable CDFs by clicking the File menu, opening the CDF Export submenu and choosing Web Embeddable.

The deployment process is similar to deploying a standalone CDF file, except for an additional step to specify whether the CDF file will reside in the same directory as the HTML webpage in which it will be embedded, or whether the CDF file will reside in a different web directory. The wizard will create a deployed version of the CDF file and provide JavaScript code that can be pasted into the source code of the webpage to display the embedded CDF. Once the generated CDF file is uploaded to the appropriate web server and the JavaScript code is placed into the appropriate webpage, any visitor to that webpage can view and interact with the content.

![](img/60910083cb2403a38f4aea323205abb9_119_1.png)

After the CDF file is posted within a website, the viewer of the CDF file still needs to install CDF Player (or Mathematica) to power the live calculations.

Similarly to saving a notebook as HTML, a deployed CDF document will retain the same content as the source Mathematica file at the time of deployment. It is a good idea to review notebooks before deploying as CDFs to make sure that cell groups are collapsed or expanded as desired before launching the deployment wizard.

Standard installations of Mathematica and CDF Player include a browser plugin that allows viewing of CDF content embedded in webpages. An example of a website with embedded CDF content is the Wolfram Demonstrations Project at: demonstrations.wolfram.com.

Updating a CDF file is easy when it is embedded into a website. Updating one file on a web server is more convenient than updating each and every copied file residing on many individual machines. For organizations that use web-based tools, like course management systems, the ability to embed interactive content into webpages without forcing visitors to leave the online environment can also be very attractive.

Finally, some special tools are available for embedding CDF content into specific frameworks, like a plugin that can be used to post CDFs to WordPress blogs. These tools are easily found by searching the Wolfram website.

## Interactive Content with CDF in the Cloud

All users of CDF files must first install CDF Player or Mathematica in order to view Mathematica-based content. CDF in the Cloud is a newer technology that simplifies the process of sharing files by using the Wolfram Cloud to power the calculations via the web. Since nothing needs to be installed for CDF in the Cloud to work, this makes sharing simple and practical. CDF in the Cloud is similar to CDF in that both provide ways to share Mathematica-based work with people who may not have Mathematica. And by eliminating any installation process, CDF in the Cloud files can include live calculations viewable on tablets or mobile devices.

The CloudDeploy function is used to create CDF in the Cloud files. A very common approach is to use this command with Manipulate statements to create interactive models that run in the cloud.

![](img/60910083cb2403a38f4aea323205abb9_121_0.png)

Although licensing is outside of the scope of this book, the concept of Cloud Credits is relevant to CDF in the Cloud. Cloud Credits govern the licensing for CDF in the Cloud documents, and each calculation that is performed by a user of a CDF in the Cloud costs a certain number of Cloud Credits. Eligible Mathematica users have some Cloud Credits built into their licenses, but additional Cloud Credits can be purchased.

## Saving Notebooks to the Cloud

The default notebook file format is easy to share with other users who will be editing or adding content. Instead of storing documents locally and sending them to collaborators via email or other channels, users of Mathematica Online can easily share notebooks stored in their Wolfram Cloud accounts. Both Mathematica on the desktop and Mathematica Online use the same notebook file format. Mathematica users can save their notebooks to the Wolfram Cloud by clicking the File menu and selecting **Save to Wolfram Cloud...**, which opens a dialog window that displays a file browser for their Wolfram Cloud storage. Mathematica Online users with notebooks stored on their local machines can log in to Mathematica Online and use the file operations buttons in the sidebar to upload notebooks to their Wolfram Cloud storage.

## Sharing and Collaborating in the Cloud

The owner of a Mathematica Online notebook can use the **Share** menu to add collaborators to the document. The owner can choose whether each collaborator has read or write access. If write access is granted, then any changes made to the notebook, either by the owner or a collaborator, are saved. Collaborators need to have their own Mathematica Online subscriptions in order to view and edit files shared with them.
