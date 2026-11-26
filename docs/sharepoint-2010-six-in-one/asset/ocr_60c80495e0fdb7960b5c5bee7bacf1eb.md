Creating views in SharePoint 2010 is essentially the same process as in 2007. Assuming that you have permissions to create views, you should navigate to your document library and select the Library tag in the Library Tools section of the Ribbon. The Create View button will be visible toward the left-hand side of the Ribbon (Figure 13-26).

![](bbox=[0.76, 0.1, 0.89, 0.23])

On the Choose A View Format splash screen, select Standard View. Give your view a new name and scroll down to the Sort section. In this area, you can sort the items in your document library by rating. In case you want to omit entries that are not highly rated, notice that the same column can be used in the Filter section (Figure 13-27).

![](bbox=[0.57, 0.25, 0.89, 0.39])

SharePoint 2010 provides another column related to ratings called Number of Ratings. This inclusion can become quite powerful. As you create your views, filter on content that is rated higher than 4, and then sort by number of ratings. This will give your users content that is not only highly rated but also extremely popular.

Setting up views to expose popular, high-rated information will certainly assist your user base. However, the downside of using views is that they are limited to only one content base. Using the Content Query Web Part pulls in content from a variety of sources in your site using the same type of logic used when creating views. Navigate to any page and click the Edit Page button in the Ribbon. Depending on the page layout you’re using, you will see Add a Web Part in various places on your page. Clicking that link brings up a Web Part menu directly beneath the Ribbon with three sections: Categories, Web Parts, and About the Web Part. In the Categories section (Figure 13-28), select Content Rollup, then click Content Query in the Web Parts area.

![](bbox=[0.5, 0.48, 0.89, 0.63])

Pick the Web Part zone that you want the Content Query Web Part to be added to and click the Add button. The Web Part will be added to the top of the Web Part zone titled Content Query. Hover over Content Query to expose another menu displaying the options to minimize, close, delete, or edit the Web Part. By selecting Edit, another menu with the properties for the Content Query Web Part will appear on your screen. From here you can alter the title of the Web Part to something more relevant. More importantly, it’s possible to edit exactly what data can be pulled into this Web Part. The first property in the Query section concerns displaying items from either all the sites, an individual site and its subsites, or a specific list. What you select will impact the next area that you have to alter, which is Additional Filters (Figure 13-29).

![](bbox=[0.63, 0.75, 0.89, 0.88])