The order of the methods shown in Table 4-7 does not reflect the order and mode they are fired in during the template-generation process. Following is the real order these methods are called:

+   1. Before any other activities happen, for any kind of wizard, the RunStarted method is called to let you initialize your wizard logic and collect information from users through the displayed UI.

+   2. The template system uses the replacement dictionary (the RunStarted method can override the default one), and creates the list of files to be added to the project. ShouldAddProjectItem is called for each file with the full physical path of the file. These filenames combine name replacements and file redirections (through the TargetFileName attribute). With this method, you can decide whether to include the file in the project. Returning true from this method tells the template system to add the file and carry out replacements in the original template file.

+   3. When all files have been added, one of the ProjectFinishedGenerating or the ProjectItemFinishedGenerating methods is called, depending on whether it is a project or an item template. In both cases, the automation object representing the project or the item is passed to the appropriate method.

+   4. For each file where the OpenInEditor attribute was set to true in the template manifest file, the BeforeOpeningFile method is called, passing the automation object representing the file.

+   5. At the very end, the RunFinished method is called.

The wizard interface implementation is really not as complex as it may seem according to Table 4-7 and the steps just described. Listing 4-10 shows how the Simple Comment Wizard does this job.

# LISTING 4-10: CommentWizard.cs

```
using System.Collections.Generic;
using Microsoft.VisualStudio.TemplateWizard;
using EnvDTE;

namespace SimpleCommentWizard
{
    class CommentWizard: IWizard
    {
        public void BeforeOpeningFile(ProjectItem projectItem)
        {
        }

        public void ProjectFinishedGenerating(Project project)
        {
        }
}
```