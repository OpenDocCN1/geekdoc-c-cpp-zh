dependent, I recommend that you create a separate properties file for each project and place that file in the Content directory. This will simplify maintenance.

Ant build and property files are candidates for inclusion in a linked project template. The build file will be a linked file, since its contents can remain consistent across projects, while the properties file will be a stub, since properties vary from project to project. If you use these files in a linked project, you may wish to assign conditions to them.[18]

To ensure that Ant build and property files do not get copied to your output builds, select the Exclude content not linked directly or indirectly from the target option on the Advanced tab for HTML targets. This ensures that your build files are not copied to your web server when you publish documents.

# ## A.4. The Ant properties file (build.properties)

Having a separate file for properties makes it easier to use the same build and properties files in different projects. You can make all your project-specific changes in one place. Example A.1 shows a properties file that you can modify to fit your projects..

To use Example A.1, replace the text in italics with the correct values for your project and save the file in the Content directory with the name build.properties. The build.xml file in Example A.2 expects the properties file to have this name.

# ### Example A.1 – Ant properties file

```
############################################################
# Properties file associated with the build.xml #
# file. Change these values to suit how you #
# have configured Flare and to suit the #
# specific project. #
############################################################
# Change the following properties

project=project_name
pdf_output_file_name=file_name.pdf
username=my_name
targetname=PDF.fltar
script_dir=C:/path/to/scripts
base=C:/path/to/flare/projects
desktop=C:/Users/name/Desktop

############################################################
# You should not need to change the following

prj_path=${base}/${project}
content=${prj_path}/Content
prjname=${prj_path}/${project}.flprj
output=${prj_path}/Output/${username}/PDF
```