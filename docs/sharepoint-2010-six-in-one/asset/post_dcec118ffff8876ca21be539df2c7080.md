
The first settings on this page are quite similar to the workflow settings you would see for nearly any out-of-the-box workflow for SharePoint. The key thing you want to note on this first page is the checkbox that says Start this Workflow to Approve Publishing a Major Version of an Item. If you want your workflow to be tied to the publishing process of a page, it’s important that you leave this checkbox checked.

If you click the Next button at the bottom of the first administration page, you will be taken to another page, which looks like the page shown in Figure 9-21.

![](img/39df14430831d855c0b5afca90612649_271_0.png)

### FIGURE 9-21

One of the first things you must decide is how many stages you want in your approval process: that is, how many times does the item need to pass approval?

The next thing you need to understand is the difference between serial and parallel approval. Serial approval means that first Person A approves the item, and then Person B approves the item. If Person A rejects the item, Person B will never even know the item was waiting for approval. Parallel approval means both Person A and Person B must approve the item, but the order in which they approve it doesn’t matter. If they both approve the item, it advances to the next stage. (You can read examples of serial and parallel approval in “The Associations Process” section of Chapter 16.)

The first section of the workflow configuration form allows you to create different stages in the approval process. For each stage, you can specify who is a part of that process, and whether the people or groups listed must approve their tasks in serial or parallel order.

The next checkbox on the page allows you to tell SharePoint whether it should assign a separate task for everyone who is a member of a group that has been added to one of the stages specified in the previous section. Say you have a group called Approvers, and Approvers contains two users: User Y and User Z. If the Approvers group has been assigned to a stage in the workflow and the Expand Groups checkbox is unchecked, it doesn't matter whether User Y or User Z approves the page; as long as one person in that group approves the page, that stage has passed approval. However, if the Expand Groups checkbox is checked, both Users Y and Z would receive a task, and they both would need to approve the item before it could pass that stage of approval.

It's generally best practice to assign a group, rather than individual users, to an approval process. This ensures that if a person becomes unavailable for a time, some other user can be added to the group and carry out the approval workflow in the first person's absence.

If no users have been added to a specific group that was assigned to the workflow, it will automatically progress to the next stage of approval.

The next section allows you to set a due date for all tasks. Because you're not actually configuring a particular workflow instance right now, but you're modifying the workflow template for all the publishing workflow instances that take place in this library, it usually doesn't make sense to populate this field with a date.

If you wanted to set a default duration for each individual task, you could do it here, by modifying the Duration per Task and Duration Unit fields.

As with the Due Date for All Tasks, it doesn't usually make sense to specify a user to copy an e-mail to, unless you want that person to be notified about every single approval workflow that gets executed for every page in the site.

At the end of the workflow configuration page, you have three checkboxes available:

- Automatically reject the document if it is rejected by any participant.
- Automatically reject the document if it is changed before the workflow is completed.
- Update the approval status after the workflow is completed (use this workflow to control content approval).

It's advisable that the last checkbox always remain checked for publishing sites if you want this approval process to tag into the publishing process.

## SITE ORGANIZATION, HIDDEN FIELDS, AND THE CONTENT QUERY WEB PART

When the World Wide Web was new, every web page was static, and the power of the Web lay in the ability to hyperlink to different pages. What this meant was that if you created a new page called Page A, and you wanted to create a link to Page B, you had to edit Page A and hard code a link to Page B on that page. Figure 9-22 gives you an idea of what this looks like.

![](img/39df14430831d855c0b5afca90612649_272_0.png)

In contrast, think about object-oriented programming. You might have an object whose type is “Car.” That Car type has properties for Number of Doors, Paint Color, and Miles per Gallon. You could create an instance of that car object and assign each of those properties a value: 4 doors, red paint, 28 MPG. You could actually create 20 different instances of your Car object. What if you needed to find out what’s in your fleet of cars? You would loop through each of your objects and retrieve each object’s property values. This looks more like what’s shown in Figure 9-23.

![](img/39df14430831d855c0b5afca90612649_273_0.png)

### FIGURE 9-23

Publishing sites are meant to work much the same way. Each publishing page is an item in a list, and works like an object, and each field that you fill in on a page is like setting a property for that page. Each time you add content to a content placeholder on your page, you’re actually adding content to a column in the page’s underlying list item. In fact, you can easily find out what column values have been populated for your page by clicking the View Properties button of the Ribbon when looking at a publishing page. Figure 9-23 showed you an example of what the properties of a publishing page might look like.

In Figure 9-24, the Page Image field contains an image that was added to the page using a rich image placeholder control. On the Properties page, it’s easy to see that the image is simply a value assigned to the Page Image column.

![](img/39df14430831d855c0b5afca90612649_273_1.png)

### FIGURE 9-24

In the same way that you looped through your Car objects to retrieve their property values so you could display those values on Page A, you could loop through publishing pages to retrieve their column values in order to display those column values from other pages on Page A, as represented in Figure 9-25.

![](img/39df14430831d855c0b5afca90612649_274_0.png)

### FIGURE 9-25

This is important to know because a key feature of SharePoint is the ability to categorize and display information in a variety of ways. More importantly, once this categorization has been implemented, SharePoint can automatically handle the display of new or updated content. You no longer have to “hard code” links to other pages; SharePoint will do the linking for you.

This can work its way out in a variety of scenarios. Imagine that you have a SharePoint site for a company that has multiple subdivisions. Each subsidiary has its own press releases that it displays on the site. Each time a new press release is written, it gets added as a publishing page in a subsidiary’s Pages library. In this scenario, you might want to have a “rollup” page that displays a list of all the press releases that have been released for a given subsidiary in the last year. At the corporate level, however, you might also want to display a list of all the press releases that have been released in the last year across all subsidiaries. Imagine how much work it would be to have to update multiple pages each time a new press release got added to a subsidiary’s site. Instead, SharePoint allows you to give it instructions telling it which content to retrieve and display. When a user clicks a link to a publishing page, that link goes to a specific destination in a specific subsite; however, links to that page can show up throughout the site collection, providing multiple avenues to get to that same information.

Here’s another scenario in which this functionality could be helpful. Say you had a site that displays product information. Each product is made up of several parts. When users view a product, they should be able to click a link for each constituent part, with that link taking them to detailed information about that part.

How could this second scenario happen? Imagine that each time users created a new page using the Parts page layout, they had the option to select one or more products in which the part is included, from a checkbox list. (This checkbox list is actually a site column of the multi-choice type, and all the available products have been preconfigured as choices in this column.) When someone visits a product page, SharePoint simply retrieves all the Parts pages in the site, then looks to see which products have been selected in the Products column of each Parts page. If the current product has been checked in the Parts page, SharePoint displays a link to that Parts page on the product page, as shown in Figure 9-26.

![](img/39df14430831d855c0b5afca90612649_274_1.png)

### FIGURE 9-26
