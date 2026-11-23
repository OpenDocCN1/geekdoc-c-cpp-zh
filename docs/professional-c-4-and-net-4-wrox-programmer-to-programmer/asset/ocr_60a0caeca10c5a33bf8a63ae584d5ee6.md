![](bbox=[0.145, 0.085, 0.795, 0.485])

# FIGURE 49-2

The VSTO project templates can be divided into the following categories:

+   - Document-level customizations
+   - Application-level add-ins
+   - SharePoint workflow templates (not shown in Figure 49-2 as these are in a separate template category)

> > Note that the previous version of VSTO included a fourth category, InfoPath form templates, which is no longer available in VSTO 4.

This chapter concentrates on the most commonly used project types, which are document-level customizations and application-level add-ins.

# Document-Level Customizations

When you create a project of this type, you will generate an assembly that will be linked to an individual document — for example a Word document, Word template, or Excel workbook. When you load the document, the associated Office application will detect the customization, load the assembly, and make the VSTO customization available.

You might use a project of this type to provide additional functionality to a particular line-of-business document, or to a whole class of documents by adding customizations to a document template. You can include code that manipulates the document and the content of the document, including any embedded objects. You can also provide custom menus, including ribbon menus that you can create using the VS Ribbon Designer.