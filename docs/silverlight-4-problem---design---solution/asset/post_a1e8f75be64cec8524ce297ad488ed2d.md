
The comment area requires you to provide a mechanism for visitors to leave HTML-based comments. As I am sure you are well aware, there is no native support in Silverlight for displaying HTML elements outside of using the new WebBrowser control in an out-of-browser scenario. This being the case, you must make use of a trick called *overlays* to achieve the desired effect. Getting this to work requires you to create a couple of DIV elements on the main FitnessTrackerPlus.aspx page that are absolutely positioned and remain hidden until the user navigates to the public journal page. Once the public journal page appears, the code needs to make the DIV elements visible and dynamically create new DIV elements containing the HTML comment text. This sounds like a pretty daunting task but as you’ll see in the “Solution,” it’s not really as complicated as it seems at first.

One additional thing to consider is how you want to structure the displayed comments. Most comment areas on websites display the name of the original poster in a hyperlink form that, when clicked, opens a new browser window to the poster’s own website. Below this is the actual HTML comment text followed by a footer element that contains the date that the post was created. In all, you’ll add three separate DIV elements for every comment associated with the page.

The final element to the user interface is the comment form itself. You should plan on creating a basic data entry form that collects a name, optional website, and of course the comment itself. Because you want visitors to post HTML and there is no support for it directly in Silverlight, you need to look at an alternative solution. Many HTML editing controls are available for standard ASP.NET websites and several of them are even free. Because you will already be overcoming a DIV to hold the HTML comments themselves, you should be able to use the same tactic to display an HTML editing control over the Silverlight data entry form as well.

In terms of which HTML editor to use, I suggest looking at the Editor control, which is available from the ASP.NET AJAX Control Toolkit. Microsoft has provided this toolkit on its CodePlex site for some time now and it has several powerful controls that work great on traditional ASP.NET websites. The controls also provide an excellent client-side programming model, so accessing them through JavaScript is a snap. In the “Solution” section you’ll see why this is so important and how easy it is to interact with the Editor control directly from the code behind page. In any case, you’ll be overlaying the Editor control on the data entry form and collecting the raw HTML from this control to support the posting of HTML comments.

> You can download the Toolkit along with all of the controls by visiting http://ajaxcontroltoolkit.codeplex.com. This site offers both the binary DLL file as well as all the source code, if you are interested.

## Database

The commenting feature of the public journal page will require the creation of a new database table. Table 9-2 shows journal_comments, which provide a place to store all the comments along with any information relevant to the poster.

### TABLE 9-2: journal_comments

| COLUMN NAME | TYPE | DESCRIPTION |
|---|---|---|
| id | integer | Unique identity of comment |
| name | varchar(255) | Name of commenter |
| website | varchar(255) | Optional website of commenter |
| comment | varchar(max) | Actual HTML-encoded comment text |
| entry_date | datetime | Date/time that comment was created |
| user_id | int | ID of associated user |

## Data Access

As soon as you created the table to hold the comments, you probably realized that that meant that another LINQ to SQL classes file would be generated. Nothing new to discuss here—just plan on adding the new .DBML file to the project and dragging the newly created table over to the designer. Finally, rebuild the ASP.NET project and you should be done.

## Business Logic

The business logic layer for the public journal page poses some interesting challenges. The first thing you need is a mechanism that provides users with a unique URL for their public journal page. You can make use of the URI routing features of the navigation framework in order to provide such a URL. The desire is to create something that can be easily bookmarked and potentially distributed to friends and family. In traditional ASP.NET sites you could accomplish something like this without difficulty if you used a query string. For example, in an ASP.NET site you could easily have one .ASPX page for public journals and display the correct information for the user by extracting a query string variable called user. Once you had the username you could do a database lookup and dynamically populate the page accordingly. In previous versions of Silverlight, you really couldn’t do this. Now, however, with the navigation framework you have full support for query strings. In the Silverlight project, you could have users distribute a URL such as http://www.fitnesstrackerplus.com/FitnessTrackerPlus.aspx/Journals/PublicJournal.aspx?username=username. A URL like this works perfectly with the navigation framework and if you combine it with the URI routing feature, you can hide the .XAML page from the URL and let visitors simply go to Journals/username. An additional entry in the UriMapper is required to route users to the public journal page from there.

Having this unique URL to the public journal page poses an additional problem, however, in that when visitors arrive at the public journal page using this direct link there won’t be a currently logged in user so the public journal settings won’t be available in the code behind. You still need these options to determine what data if any should be displayed on the page. You can’t really use the existing AuthenticationService class to retrieve the user profile because that would require logging into the site, which you don’t want to do in this case. Instead, you need to add a new DomainService that retrieves a custom public journal settings class using only the username that is available from the query string variable. Along with the settings, you'll need some additional methods in this new service that handle both the creation and retrieval of any comments associated with the public journal.

## User Interface Code Behind

In the code behind for the public journal page, you need to handle a few things, including:

- Extracting the username from the query string in order to look up the correct public journal settings from the database.
- Determining if the user has enabled sharing the public journal. If not, use the navigation service to redirect the user back to the main FitnessTrackerPlus home page. If sharing is enabled, you need to determine what data is shared and load the necessary items from the various domain services you have already created. For example, if the user has opted to enable sharing food log entries, you use the FoodService to retrieve all the entries for the currently selected date and bind the data to the read-only food log DataGrid control. You must repeat the same operation for the exercise and measurement log entries.
- If comments are enabled, loading all available comments using the JournalService and creating individual DIV elements for each of the comments. You'll then need to add all these DIV elements to the innerHTML property of the comment area DIV located on the FitnessTrackerPlus.aspx page.
- Making the hidden DIV visible and positioning it in the correct location on the Silverlight control.
- Using the HTML DOM Bridge feature of Silverlight to collect the HTML comment text from the Editor control and saving new comment items in the database when the visitor clicks the Submit button.

Again, don't worry yet about the details of this HTML integration; at this point you are just making technology and design decisions. The next section covers how you put all these things together so that they work.

## SOLUTION

There is a ton of work to do here in this chapter’s “Solution” section. You first need to create the public journal settings page, which involves making some modifications to the existing custom profile created way back in the second chapter. You’ll also create a new DomainService to handle all the public journal operations. Once you have completed the settings page, it’s time to move on to the public journal page itself, which is where the bulk of the work will be. Here, you’ll see how to use the HTML Editor control of the ASP.NET Ajax Control Toolkit to allow visitors of this page to leave HTML-based comments. You’ll also see how to display these comments by overlaying HTML elements over the existing Silverlight plug-in. Finally, you’ll make use of the navigation framework in order to provide a unique URL to the public journal page that users can share with others.
