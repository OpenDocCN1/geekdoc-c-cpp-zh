You have two choices for preparing the separate glossary for print. You can use an existing HTML glossary, or you can create a Flare glossary (.flglo) file using the scripts described earlier in this chapter and then use the script shown in Example 7.7 to generate the glossary file.

If you don't plan to edit or add to your glossary after importing it into Flare, you can simply use your HTML glossary for print. In that case, the only additional preparation you need is to either create a separate TOC for print or add the MadCap:conditions attribute.

However, if you do plan to make changes to the glossary, use the script shown in Example 7.7 to generate your print glossary. This allows you to maintain your glossary in one place. When you edit your glossary topic files, you simply run the script again to update the print version. The script copies plain-text and linked topic entries into the output file, so the resulting file contains the full text of both types of entries. The script also preserves the value of the SortAs attribute and sorts by this attribute when it is present.

To use this script do the following:

+   - Create a Flare glossary file (.flglo). The script shown in Example 7.5 builds a Flare glossary that will work with this script. Call the script with this file name as the parameter.
+   - Ensure that all glossary topic files are in the same directory. If you created your glossary topics using the script shown in Example 7.4, this will not be an issue.
+   - Execute the script from the directory that contains your glossary topic files.[5]

# Example 7.7 – Script to create print glossary

```
<?php
/**
 * Linked glossary entries can't be output in PDF.
 * This script creates a custom glossary page for PDF
 * output. All glossary topic files must be in the same
 * directory and this script must be executed from that
 * directory. The styles for p.gloss_term and
 * p.gloss_letter are in the page <head>.
 * © 2017 Moneris Solutions Corporation, CC-BY-NC -SA 4.0
 * @param string $argv[1] The path to your flglo file
 */
// flglo file
$source = $argv[1]; ①
//save to current directory
$dest = "print_glossary.html";
$doc = new DOMDocument();
$doc = new DOMDocument();
$doc->formatOutput = true;
$doc->load($source);
$xpath = new DOMXPath($doc);
//get all GlossaryEntry nodes
```