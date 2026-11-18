
|--- normalPage.flprj
|--- Snippets ⑧
|   |--- third_party.flsnp
|--- StyleSheets ⑨
|   |--- flare.css
--- Project ⑩
|--- Advanced
|--- ConditionTagSets ⑪
|   |--- General.flcts
--- Destinations
|--- Glossaries ⑫
|   |--- myglossary.flglo
--- Imports ⑬
|   |--- source_project.flimpfl
|   |--- external_html.flimphtml
--- Skins ⑭
|   |--- blueprint.flskn
|   |--- HTML5 - Tripane.flskn
|   |--- LightGrey.flskn
--- Targets ⑮
|   |--- HTML5_Tripane.fltar
|   |--- PDF.fltar
|   |--- word.fltar
--- TOCs ⑯
|   |--- mytoc.fltoc
--- Users
|   |--- Username
--- Variables ⑰
|   |--- General.flvar

- ① The top-level directory for your project. By default, Flare creates projects in the My Projects directory, which can be found in either the Documents or My Documents directory. However, you can put your project anywhere in the file system. When tags or attributes reference project resources, the path is mapped relative to this directory.

- ② The project file has the same name as the directory and uses the file extension .flprj.

- ③ The Content directory contains content files and related subdirectories. Flare topic files can appear in this directory or in a subdirectory. When you import HTML files, Flare creates a new subdirectory in this directory and preserves the existing file extensions.

- ④ The Resources directory contains project resources such as CSS, image, and JavaScript files. When you import HTML files, you can tell Flare to copy resources to subdirectories under this directory (e.g., Images for image files). Flare automatically adjusts the paths in content files so resources can be found.

- 5 The Images directory is the default directory for image files.

- 6 The MasterPages directory contains Flare master pages, which provide a convenient way to set up content, such as headers or footers, that should appear on every page.

- 7 The PageLayouts directory contains templates for formatting print output.

- 8 The Snippets directory contains content fragments known as snippets. Rather than cutting and pasting to reuse content, you can create a snippet and reference it in multiple places.

- 9 The StyleSheets directory contains CSS files. Flare creates a default style sheet in this directory, and you can copy your own style sheets into this directory.

- 10 The Project directory contains files that determine various properties of your project, such as how content is presented to users and how topics are ordered.

- 11 The ConditionTagSets directory contains files for controlling conditional content. See Section 10.2.1, “Conditional text” for more information about conditional content.

- 12 The Glossaries directory contains glossary files. Glossary definitions may be included in a glossary file or in separate topic files stored under the Contents directory. See Chapter 7, Glossaries, for more information about glossaries.

- 13 The Imports directory contains files that track imported files. .flimpfl files identify linked projects and .flimphtml files track imported HTML file sets.

- 14 The Skins directory contains skin files, which determine the behavior and the look and feel of HTML output.

- The `Targets` directory contains `target` files. Each project must have at least one target file.

- 16 The `TOCs` directory contains Flare TOC files, which determine the order of and relationships between topic files. There must be at least one TOC file in each project.

- 17 The `Variables` directory contains variable definitions.

[11] Each file type used by Flare has its own extension. You can look up these extensions in Table B.1, “Flare XML files,” in Appendix B.

## Chapter 3. The Tool Kit

Existing HTML files, or files that have been converted to HTML, may require extensive clean up before you can successfully import them into Flare. If you run into too many problems that require a manual fix, you may begin to think that starting from scratch or cutting and pasting plain text would be a better alternative.

Fortunately, there is a wide variety of tools you can use to avoid most manual fixes. This section describes the most important of those tools and their capabilities. When a pneumatic nailer is readily available, why use a hammer?

These tools can help with some of the following tasks:

- Creating XHTML files
- Fixing and validating HTML files
- Formatting HTML files
- Removing proprietary styling
- Adding an XML declaration
- Properly formatting verbatim blocks

If you work with XML or HTML files, you may be familiar with some of the tools presented here. Even so, don't skip this chapter unless you already know how to handle tasks such as removing redundant namespace declarations or adding name attributes to anchor tags.

All of the tools discussed here are available on Windows, Mac OS X, and Linux, so if you are importing HTML files from an operating system other than Windows, you can prepare your files on that operating system before you move them. Most of these are command-line tools, so you will need to be comfortable working from the command prompt, but that also means you can write scripts that use these tools to automate tasks.

### 3.1. tidy

Some HTML files, especially those converted from other tools, contain proprietary tags and inline CSS code, which can be daunting. The tidy command will help you clean up extraneous material and make your HTML more readable. tidy has been around for many years but has recently been updated and revitalized by the HTML Tidy Advocacy Community Group (http://www.htacg.org). To take advantage of recent improvements to tidy, be sure to download the latest executable file for your platform from http://binaries.html-tidy.org.

Tidy can also validate and fix HTML markup and remove proprietary attributes, such as those that are created when Microsoft Word exports HTML. Importing content into Flare is much easier when you use **tidy** to validate your HTML and remove unnecessary markup.

### Note

During import, Flare tries to fix HTML and can convert HTML to XHTML. However the import process is not foolproof, so it is better to discover and handle problems before you begin importing. In addition, if you want to import files into Flare by copying them into the `Content` directory, rather than using the Flare interface, those files must be valid XHTML.

The **tidy** command line has numerous options, and it can be cumbersome to specify those options every time you use the command.

Since most users use the same options repeatedly, **tidy** lets you define options in a configuration file. Example 3.1 shows a sample configuration file. It has some standard options and some options (highlighted in bold text) that have a direct impact on your ability to import HTML files into Flare. You can override an option specified in the configuration file by specifying the desired value for that option on the command line.

### Note

For a complete list of the available options see HTML Tidy 5.2.0 Options Quick Reference. From the command line you can display all the available configuration file options by issuing the command **tidy -help-config**. The command-line options sometimes differ from the configuration file options so use **tidy -help** to identify the command-line options.

### Example 3.1 – tidy configuration file

```
// Use in the following way:
// tidy -config \path\to\tidy.conf -m <file>.html.
// If HTML_TIDY is set, no need to specify config file
// -m updates the file in place
clean: yes
merge-divs: yes
bare: yes
drop-empty-paras: yes
show-warnings: no
drop-proprietary-attributes: yes
output-xhtml: yes
// character encoding options
ascii-chars: no
char-encoding: utf8
//newline: CRLF
// pretty print options
indent: auto
indent-spaces: 2
word-2000: yes
wrap: 72
tab-size: 2
preserve-entities: no
join-styles: yes
//drop-empty-paras: yes
add-xml-decl: yes
add-xml-space: yes
anchor-as-name: yes
```

The options set in Example 3.1 are:

- • clean – Replace presentational tags with CSS. Presentation should be controlled by CSS rather than by embedded HTML tags. This option will remove tags such as <center> and create a CSS style block within the <head> of the HTML page.
- • merge-divs – Merge nested <div> tags. Conversion to HTML sometimes introduces unnecessary <div> tags. This option will not affect tags with id or class attributes.
- • bare – Strip Microsoft-specific HTML.
- • drop-empty-paras – Drop or keep empty <p> tags. Conversion to HTML sometimes introduces unnecessary <p> tags.
- • show-warnings – Display or suppress output warnings. Warnings can be distracting, but in some circumstances you may want to display them.
- • drop-proprietary-attributes – Remove proprietary attributes. Proprietary attributes may cause Flare import to fail.
- • output-xhtml – Tell tidy whether or not to generate XHTML. Flare expects XML compliant HTML so if the HTML you are importing is not XHTML, then this option will create XHTML.

From the command line you can specify this option using -asxhtml.

- • char-encoding – Specify the character encoding for both input and output. Change this option if undefined characters show up in the output. Using ascii instead of utf8 may resolve any issues you encounter.
- • newline – Specify the line terminator. If you are moving files from a non-Windows operating system you should specify CRLF.
- • ascii-characters – Specify whether or not to convert named entities such as &ndash; to their closest ASCII equivalent. This option modifies the behavior of the clean option.
- • indent – Define how tidy should indent block-level tags.
- • indent-spaces – Specify the number of spaces for indentation.
- • word-2000 – Remove surplus Word insertions. If your HTML file was originally a Word file, set this option to yes.
- • wrap – Specify the column width for wrapping text.
- • tab-size – Specify the number of spaces for tab stops.
- • preserve-entities – Specify whether or not to preserve entities.
- • join-styles – Specify whether or not to combine style elements where multiple
