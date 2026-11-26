# TABLE 9-2: journal_comments

| COLUMN NAME | TYPE | DESCRIPTION |
|---|---|---|
| id | integer | Unique identity of comment |
| name | varchar(255) | Name of commenter |
| website | varchar(255) | Optional website of commenter |
| comment | varchar(max) | Actual HTML-encoded comment text |
| entry_date | datetime | Date/time that comment was created |
| user_id | int | ID of associated user |

# Data Access

As soon as you created the table to hold the comments, you probably realized that that meant that another LINQ to SQL classes file would be generated. Nothing new to discuss here—just plan on adding the new .DBML file to the project and dragging the newly created table over to the designer. Finally, rebuild the ASP.NET project and you should be done.

# Business Logic

The business logic layer for the public journal page poses some interesting challenges. The first thing you need is a mechanism that provides users with a unique URL for their public journal page. You can make use of the URI routing features of the navigation framework in order to provide such a URL. The desire is to create something that can be easily bookmarked and potentially distributed to friends and family. In traditional ASP.NET sites you could accomplish something like this without difficulty if you used a query string. For example, in an ASP.NET site you could easily have one .ASPX page for public journals and display the correct information for the user by extracting a query string variable called user. Once you had the username you could do a database lookup and dynamically populate the page accordingly. In previous versions of Silverlight, you really couldn’t do this. Now, however, with the navigation framework you have full support for query strings. In the Silverlight project, you could have users distribute a URL such as http://www.fitnessrackerplus.com/FitnessTrackerPlus.aspx/Journals/PublicJournal.aspx?username=username. A URL like this works perfectly with the navigation framework and if you combine it with the URI routing feature, you can hide the .XAML page from the URL and let visitors simply go to Journals/username. An additional entry in the UriMapper is required to route users to the public journal page from there.

Having this unique URL to the public journal page poses an additional problem, however, in that when visitors arrive at the public journal page using this direct link there won’t be a currently logged in user so the public journal settings won’t be available in the code behind. You still need these options to determine what data if any should be displayed on the page. You can’t really use the existing AuthenticationService class to retrieve the user profile because that would require logging into the site, which you don’t want to do in this case. Instead, you need to add a new DomainService that retrieves a custom public journal settings class using only the username that is available from the query string variable.