
## Sort Results

A powerful feature in the user interface is sorting. SharePoint Server 2010 allows the user to sort results by relevance and date modified, which can aid in many general document searches. But additional sorting is necessary for more specific searches. FAST provides the ability to sort based on metadata and on relevance ranking profiles. In this way a user can sort based on a single rank or on a property; providing a much more efficient way to browse through search results.

## Query Syntax

Most users are familiar with entering keyword terms into a search box to query for results. SharePoint begins with basic keyword query syntax but adds more capability in the form of property, wildcard, and Boolean query syntax.

Keyword syntax is straightforward. The user enters a term or phrase into the search box, and the query engine delivers results based on the term or phrase. SharePoint allows the use of quotations around phrases to query for exact matches of a set of words. It also allows the use of the + and – operators for inclusion and exclusion of terms. For example, a search for “acme +project” will return results that have both keywords (acme and project) in the results. Alternatively, a search for “acme – project” will return results that have had any project items removed from the results.

Property filters allow the user to enter in a property name:value-type search. These are managed properties that are associated with content by the indexer and work in the same way as property searches using the Advanced Search page. The user enters the property name followed by a colon followed by the expected property value. For example: author: Ken Schaefer would return all content authored by Ken Schaefer. The limitation to property filter searches in SharePoint is that there’s no easy way to know what properties are configured as managed properties, which the end user can put into the search box.

Wildcard search is a new feature in SharePoint 2010 that allows the user to enter an asterisk character at the end of a keyword. For example, a search for “ac*” could return results for academic, acme, and so on.

Another addition in SharePoint 2010 is Boolean syntax. Users may enter search terms using parentheses to organize the order in which search terms are utilized in the query. The user may also use AND, OR, and NOT to specify how matches are handled, as well as <, >, <=, and >= to refine the matches even more.

## SOCIAL SEARCH

Social Search is a capability unique to SharePoint Server 2010 and FAST Search Server 2010 for SharePoint. SharePoint’s profile and MySite capabilities are integrated with search to provide a search experience that combines traditional personal contact search with the best features of social networking. This allows the organization to begin identifying areas of expertise and locating the most active contributors of content and institutional knowledge.

## People Search

Searching for people in organizations presents special challenges. In the past, solutions that provided People Search-like capabilities were nothing more than enhanced address books. The challenge for People Search (Figure 18-9) today is that users are accustomed to looking up people through social networks to gather much more than simple e-mail address and contact information. Today's social networks provide search users with visibility into people's activities, their expertise, and other information about the person. Organizations have struggled for years to find solutions that can offer the organization the same kinds of information the public social networks provide. SharePoint addresses all these challenges in its Social Search capabilities.

![](img/39df14430831d855c0b5afca90612649_510_0.png)

FIGURE 18-9

People Search is limited to the two SharePoint products (SharePoint Server 2010 and FAST Search Server 2010 for SharePoint) because it relies on the user profile capabilities of the SharePoint platform. User profiles combined with the MySite features of SharePoint provide an information-rich platform for personnel data that in many ways resembles a social networking site and which leverages many of the best features of those social sites, such as microblogging, personal profile information, and organizational information.

Search results in the People Search results page reflect much of the information that is stored in user profiles and on the MySite page (Figure 18-9). Personal pictures, About Me descriptions, and Ask Me About content are gleaned from the data entered into a person's MySite page and presented as part of the result, allowing search users to quickly browse important information about the person.

This is important to the search user who is looking for experts in a particular area or isn't sure if the person she is looking at is Erik from accounting or Erik from sales.

People Search also allows search users to locate content that is authored by a particular person. For example, a search user goes to a training course that was put together and presented by Sally Smith. Sally presented a PowerPoint slide deck that she uploaded to a SharePoint site that is indexed by the crawler. Perhaps the search user has forgotten the exact name of the training, or the particular PowerPoint slide deck isn't coming up in the search results. People Search provides a solution to this problem by allowing the search user to dig into content authored by a person through a hyperlink in the results pane.

One really neat feature in MySite, presented by People Search results, is a view into the organizational chart using the Silverlight-based organizational viewer. This is a dynamic, animated organizational browser that shows the organization chart from the selected person's position in the organization, in the form of sliding panes that show peers, subordinates, and superiors.

Despite the abundance of rich information that the People Search results page displays, it is highly dependent on profiles and MySite personal sites. If you plan to leverage this capability in any meaningful way, you must make a special effort to make sure that profiles are complete and imported into SharePoint. In most organizations, user profiles will be maintained in Active Directory. Active Directory allows the management of a great deal of contact and organizational information about each person in the organization. Similarly, SharePoint has the capability to maintain personnel information in its own profiles. The decision for most organizations is to determine which system will be the system of record that will be maintained with all the necessary information. If your organization determines that AD will be the system of record, you will need to set up SharePoint to use the User Profile Synchronization Service (a topic beyond the scope of this chapter).

People results are also dependent on the content that individual users put into their MySite pages. If these users don't fill in the About Me and Ask Me About sections of their MySite personal site, that information will not appear in the search results. To effectively leverage People Search in SharePoint it is important to make MySite available to the users and to encourage them to fill in the information in their MySite profiles. Otherwise, many of the social-search enhancements that SharePoint offers are useless.

## How Social Behavior Influences Relevance

SharePoint Search's relevance calculations take into account all aspects of social search, from content that people author, the relative location of people in the organizational charts, content entered into MySite personal profiles, and tags that people use on content. These additional capabilities that are found only in the SharePoint search products take search to a new level by presenting results in a context-oriented fashion that is personally relevant to the search user.

One of the key ways that SharePoint calculates relevance is through social distance based on the organizational chart. Content that is authored, modified, and tagged by people who are directly connected in the organization chart will appear before content of people who are many degrees away. SharePoint also takes into account any tagging or feedback that people close to the searcher have applied to content, which will also cause results to bubble up in relevance.
