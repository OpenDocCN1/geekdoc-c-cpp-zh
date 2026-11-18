```
function appendEntry($doc, $entry) { ④
// This simply appends the $entry. Implement logic
// to change this.
// $doc->documentElement->appendChild($entry);
}
?>
```

+   ① This query finds the first heading tag in a file (<h1>, <h2> or <h3>).

+   ② If you are using Flare 2017 you do not need to to look up a header tag for the Title attribute. Simply set the title to a system variable such as [%System.LinkedHeader%]. For more information see Section 6.3, “TOCs and System Variables in Flare 2017”.

+   ③ This code assumes the current directory resides (or will reside) under the Contents directory and sets the Link attribute accordingly.

+   ④ This function appends TOC entries to the output. In practice, this means that the entries will be sorted alphabetically by file name. If you want a different ordering, you can implement different logic here or in the foreach loop that calls this function.

# Warning

If you create your own TOC for auto-synced files, you need to remove the auto-generated TOC file or ensure that it is not used by Flare.

# 9.2. Glossary files

Flare creates a default glossary file named Glossary for each new project. You’ll find this file in the Glossaries folder in the Project Organizer. You can delete this file by right clicking it and choosing the delete option or by using Windows Explorer.

To add a glossary file to a project, copy it to the Project\Glossaries directory. If you have removed the default glossary, the new one automatically becomes the default.

To associate a glossary with a target, open the Target Editor from the Project Organizer window by double clicking a target. Choose the Glossary tab, and you should see a panel like the one in Figure 9.1.