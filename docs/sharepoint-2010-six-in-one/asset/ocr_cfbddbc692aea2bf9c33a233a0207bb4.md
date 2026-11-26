+   9. Select the module called Module1 in your Solution Explorer, and rename in Page Layouts. Delete the file inside the module called Sample.txt.

+   10. Open up the Elements.xml inside the module. You should see a module element that says `<Module Name="Page Layouts">`. Add the following attribute to the module, telling SharePoint that the files in this module are to be deployed to the Master Page gallery (which has a URL of /_catalogs/masterpage): `Url="catalogs/masterpage"`. Your new module element should now look like this: `<Module Name="Page Layouts" Url="_catalogs/masterpage">`.

+   11. Right-click the project in your Solution Explorer and select Add ➤ New Item. Add a new Text File, (under the C# ➤ General section), but give it a name of Bio.aspx. (If you tried to add an ASPX page using the default project item template, Visual Studio would also add a code-behind file, which in this case you do not need.)

+   12. Open up SharePoint Designer. Open up the Biography.aspx page layout you created in the previous example, and edit it in Advanced Mode. Copy the entire page markup, and paste it into the Bio.aspx page you just created in Visual Studio.

+   13. Look at the Page directive of your Bio.aspx page in Visual Studio. (This is the first line of code, that starts with `<%@ Page`.) Scroll toward the end of the line. If you find the following text, delete it: `meta:progid="SharePoint.WebPartPage.Document" meta:webpartpageexpansion="full"`. (If you do not remove these tags, SharePoint will think that your page has been customized from its original version, even though it has not.)

+   14. Now look at the markup in your new page. Find the control that starts with `<PublishingWebControls:RichImageField>`. Notice that the FieldName property of the control is actually a GUID. To make the field more readable, it's possible to replace this value with the field's internal name. In our Visual Studio solution, our field has an internal name of BioImage. Replace the GUID you find in the FieldName attribute with the word BioImage, so your control now looks like this: `<PublishingWebControls:RichImageField FieldName="BioImage" runat="server" id="RichImageField"/> </PublishingWebControls:RichImageField>`.

+   15. Repeat the same process with the `<SharePointWebControls:TextField />` control, replacing the FieldName property value with the word Title.

+   16. Repeat the same process, this time replacing the `<PublishingWebControls:RichHtmlField />` control's FieldName property value with the Bio Data field's internal name, BioData.

+   17. Next, open with the Elements.xml file inside your Page Layouts module. Notice that your new Bio.aspx file has been added to the parent Module element that you edited in a previous step.

+   18. The File element has a url property value of Page Layouts/Bio.aspx by default. Remove Page Layouts/ from the URL, so the new property looks like this: `Url="Bio.aspx"`. (If you don't make this change, SharePoint will try to deploy your page layout to a folder called Page Layouts inside the Master Page gallery.)

+   19. Add the following property to the File element: `Type="GhostableInLibrary"`. (Without this, the page layout will not be visible to you when choosing a layout.) Your new File