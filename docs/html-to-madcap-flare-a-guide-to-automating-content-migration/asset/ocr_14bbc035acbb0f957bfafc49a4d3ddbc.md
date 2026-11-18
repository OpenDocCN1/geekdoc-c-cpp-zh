# Appendix B. Cheat Sheets

This appendix contains two tables. Table B.1 lists the Flare XML files discussed in this book in alphabetical order. The Table B.1 shows the file extension, type of file, location, and description of the file. Table B.2 lists tasks related to importing HTML files into Flare.

# Table B.1 – Flare XML files

| Extension | Type | Location | Description |
| :--- | :--- | :--- | :--- |
| flcts | condition sets | Project\ConditionTagSets | Define conditions for the project. |
| flglo | glossaries | Project\Glossaries | Contain glossary entries and either the definition or a link to a topic file that contains the definition. |
| flimpfl | imported Flare projects | Project\Imports | Created when you use Global Project linking. These files allow Flare to synchronize files before building output. |
| flimphtml | imported HTML files | Project\Imports | Track imported HTML file sets. These files allow Flare to synchronize files before building output. |
| flmsp | master pages | Content\Resources\MasterPages | Contain content common to all pages in HTML output. |
| flpgl | page layouts | Content\Resources\PageLayouts | Define the page layout for printed output formats. |
| flprj | project files | top level project directory | Define project properties. Properties defined here may be overridden by properties defined in target files. |
| flskn | skins | Project\Skins | Define the look and feel of the output documentation. |
| flsnip | snippets | Content\Resources\Snippets | Contain content that is reused throughout a project. |
| fltar | targets | Project\Targets | Define output types. Targets can have their own style sheets and master pages. |
| fltoc | TOC files | Project\TOCs | Define the document structure. Similar to DITA map files. There can be any number of TOC files. |