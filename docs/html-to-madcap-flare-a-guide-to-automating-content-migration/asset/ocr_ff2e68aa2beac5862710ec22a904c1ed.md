```
|--- normalPage.flpgl
|--- Snippets ⑧
|   |--- third_party.flsnp
|--- StyleSheets ⑨
|   |--- flare.css
--- Project ⑩
|--- Advanced
|--- ConditionTagSets ⑪
|   |--- General.flcts
|--- Destinations
|--- Glossaries ⑫
|   |--- myglossary.flglo
|--- Imports ⑬
|   |--- source_project.flimpfl
|   |--- external_html.flimphtml
|--- Skins ⑭
|   |--- blueprint.flskn
|   |--- HTML5 - Tripane.flskn
|   |--- LightGrey.flskn
|--- Targets ⑮
|   |--- HTML5_Tripane.fltar
|   |--- PDF.fltar
|   |--- word.fltar
|--- TOCs ⑯
|   |--- mytoc.fltoc
|--- Users
|   |--- Username
|--- Variables ⑰
|   |--- General.flvar
```

+   ① The top-level directory for your project. By default, Flare creates projects in the My Projects directory, which can be found in either the Documents or My Documents directory. However, you can put your project anywhere in the file system. When tags or attributes reference project resources, the path is mapped relative to this directory.

+   ② The project file has the same name as the directory and uses the file extension .flprj.

+   ③ The Content directory contains content files and related subdirectories. Flare topic files can appear in this directory or in a subdirectory. When you import HTML files, Flare creates a new subdirectory in this directory and preserves the existing file extensions.

+   ④ The Resources directory contains project resources such as CSS, image, and JavaScript files. When you import HTML files, you can tell Flare to copy resources to subdirectories under this directory (e.g., Images for image files).