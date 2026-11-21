# # How to create and develop content pages

Once you create a master page, you can create and develop the content pages for the master page. The topics that follow show how.

# ## How to create a content page

Figure 9-4 shows how to create a content page. To create the Default.aspx content page, you can use first procedure. For most pages, though, you'll use the same procedure to create a content page that you use to create a regular page, but you'll also check the Select Master Page check box. Then, you can choose the master page you want to use for the content page from the Select a Master Page dialog box that's displayed.

The Visual Studio example in this figure shows the code that's generated when you create a new content page named Order. Although the Page directive includes the same information as a regular ASP.NET page, it also includes a MasterPageFile attribute that specifies the master page that you selected.

Unlike normal ASP.NET pages, though, content pages don't include a DOCTYPE directive or any structural HTML elements such as html, head, body, or form elements. That's because those elements are provided by the master page. Instead, the content page includes one ASP.NET Content element for each content placeholder in the master page. In this case, because the master page contains two placeholders, the content page contains two Content elements.

As you can see, the ContentPlaceHolderID attributes of these elements identify which placeholders they're associated with. Then, you place the content for the page between the start and end tags of the Content elements.

This figure also includes a procedure for converting a regular page to a content page. You'll need to follow this procedure if you start a regular web site without using master pages, and later decide to use master pages. Unfortunately, though, Visual Studio doesn't provide a way to automatically do this. As a result, you'll have to manually edit each of the pages to add the MasterPageFile attribute to the Page directive, remove the DOCTYPE directive and structural HTML elements (html, head, body, and form), and add one or more Content elements.

Because this conversion procedure is error prone, it pays to use master pages for all but the simplest of applications, even if each master page contains only the content placeholders. Then, when you're ready to provide a consistent look to the pages within the application, you can enhance the master pages.

For the record, you can also use two other methods for specifying which master page is used for a content page. First, you can add a masterPageFile attribute to the pages element in the web.config file that specifies the master page that will apply to all content pages that don't specify a master file. Second, you can specify the master page at runtime by setting the MasterPageFile attribute of the page in the Page_PreInit method. Note, however, that the Web Forms Designer doesn't support either of these techniques so you won't be able to view or edit the content pages in Design view.