
In a previous section we discussed the My Content core section of My Site and how this is essentially a SharePoint site where individual users can create anything they want and apply custom permissions to their SharePoint items. When visiting other My Site personal sites, the items displayed in the Content subsection of My Profile are based on those custom permissions that the owner declared. The typical SharePoint security trimming is being applied to items in this subsection as well, meaning that if you do not have rights to the item, that item will not be visible.

The Tags and Notes subsection is dedicated to social computing data for the specified user. The Tag Cloud Web Part is available and used to sort information listed in the Activities list. The Activities list can be sorted by month, tags, or tag type. Visiting users can quickly view tags or notes, which then assist in finding related activities. It is also possible to administer existing tags by marking tags as private or deleting them. (Keep in mind that this is only possible with your own tags, not with those of others.) The same Tag Cloud Web Part used in this subsection is available for other SharePoint sites and is a great tool to filter content based on tags.

The Colleagues subsection will be pre-populated by suggestions made from Active Directory integration. These suggestions can be altered manually and organized into subgroups. Users can add their own colleagues to enhance the relationships set from Active Directory. Colleague management is important because this fuels the second aspect of the newsfeed. Social activity from colleagues will appear in the individual's newsfeed even if that activity is not related to any tags that match the individual's interests.

The last subsection, Memberships, lists all sites and distribution lists to which the user belongs. These memberships are compiled automatically and can be altered later by the individual.

SharePoint 2010 collects and displays social data in order to portray or attach a personal depiction of each user. As with other networking sites, users may prefer to share more information with friends than with strangers, and it is possible to mark notes and certain social attributes as private. Because the individual's colleagues are mapped into groups, it is possible to display data in a different manner to people who share the same team.

## WHY SOCIAL NETWORKING WITH SHAREPOINT 2010 IS IMPORTANT

SharePoint 2010 brings a flurry of new social media features to the public with tagging, rating, and a revamped My Site experience.

The My Site functionality has been revisited with SharePoint 2010. Individual activity is now captured into a newsfeed. Your SharePoint activity in relation to social tagging and rating is now shared. It is possible to extend your social activity with the entire company/community or simply with your teammates/colleagues. A similar type of status that many will be familiar with from Facebook and Twitter is now being used in SharePoint as well.

In relation to social computing, a status entry is best described as another channel of communication — of letting people know your “status” in terms of your life and interests. The purpose of creating a status is to convey information, feelings, or ideas to others without having to engage in conversation with each individual. When creating a status, you might not know who will read it or even who will reply to it. More importantly, the action of posting a status update might spark a conversation with others who share an idea or interest conveyed by your status update. Each individual status update may cater to a different set of friends or colleagues. Over time, the status updates of one individual will portray an accurate representation of what interests that individual has and what type of projects that individual has worked on. Either directly, through statuses, or indirectly, through the activities users are tagging, it’s possible to know exactly what anyone inside your company is working on.

As tagging becomes more prevalent in your company, you will see related project items emerge from the information pile. Teammates will be able to find related documents far more easily. Outsiders will be able to jump into a project, find all the related information, and participate more quickly. SharePoint now allows you to tag *external* content also. In the past, you might have had to create a wiki site to house external links. This approach is somewhat tedious and does not scale very well. Now it’s possible to tag external sites with just a click of a button. Your existing projects will have an additional dimension with the addition of external reference material.

SharePoint 2010’s rating system is yet another extremely important addition to social computing. With MOSS 2007 it was possible to bookmark your favorite items or documents, but it wasn’t easy to share those items with others, especially if no one asked you for them. This ratings process allows others inside your institution to readily find highly rated items. Data finds individual users by incorporating tagging into newsfeeds. People who aren’t classified as friends or colleagues can still contribute by tagging items that match individual interests. The process of inefficient reading and sifting through data is slowly being eliminated. Highly rated, extremely helpful items now find *you* with SharePoint 2010.

To complement existing taxonomies, SharePoint will provide a “folksonomy” based on the practice and method of creating and managing tags in a social and collaborative environment. Folksonomy is essentially a user-generated taxonomy. As user adoption grows, the sheer number of social tags inside a folksonomy will develop into a large collection of terms. This folksonomy will provide a more accurate portrayal of how content should be organized based on the community. The Tag Cloud Web Part will become more efficient as the folksonomy grows. This in return will enable users to filter and find related content far more easily than the typical search experience.

In the past, search was the only way to find additional documents or related artifacts within the organization. SharePoint 2010 not only brings content closer to its audience but brings the author closer to the audience as well. Finding content is one aspect, but now it is easier to find colleagues who share interests with the author. The integration with Office 2010 (with Outlook or Office Communicator) makes it easy to contact segregated teams. Content-aware Web Parts with an active community make finding SharePoint items significantly easier.

## PLANNING FOR SOCIAL COMPUTING

SharePoint 2010 will be no different than earlier versions of SharePoint in regard to planning — planning will dictate how successful your SharePoint installation will be within your organization. With proper planning and governance, users will flock to your farm. Without high user adoption, SharePoint will fail, especially in regard to social computing data. It should be obvious that if no one uses your platform, you will be left with no one to tag anything.

About 80 percent of your time should be devoted to planning and 20 percent to pure development. Obviously that statement doesn't touch on every aspect of the software development cycle. However, it should give you a good idea about the effort you need to make in planning for social computing and collaboration.

### Governance Planning

Governance planning with SharePoint is quickly becoming one of the more confusing terms used in the community. Ask 10 different people what governance is and they will describe it in 10 different ways. One definition of governance is: “Accountability for consistent, cohesive policies, processes, and decision rights.” That formal definition may seem too broad to be helpful, and it seems clear that governance will differ according to the people and projects involved. But the intent of each different governance plan is the same. A new tool is being introduced to the company; let’s set up a plan so we know how the tool should be used. This section concentrates on two proposed aspects of governance: security and terms.

### Security

When enabling social computing, each feature is turned on by default. However, there may be instances where this functionality should be turned on for a small subset of users. It is fairly easy to set up access for a group of individuals in pilot program participation. In most environments, the baseline of all SharePoint profiles will come from synchronization with Active Directory. There may be groups in Active Directory that do not have a client machine and do not need to have any interaction with SharePoint. SharePoint 2010 has three permission sets related to social computing:

- Create personal site.
- Use social features.
- Use personal features.

These permission sets adds the questions regarding how many users can create personal sites, who are allowed to tag SharePoint items, and whether users can alter their profiles. For more information on this subject, visit “Plan for My Site Websites – Determine Users and User Permissions” at http://technet.microsoft.com/en-us/library/cc262506.aspx#section3.

### Terms

SharePoint 2010 allows users to create their own tags or to pick tags from an existing Term Set. The user-generated terms will be stored in the Keyword Term Set. As this set grows, the suggestions become more robust. However, it would be helpful to create Term Sets ahead of time to assist with proper classification. Not only can these Term Sets be created, but ownership can be determined as well.

Creating terms ahead of time will cut down confusion with users. User-generated tags can include an array of different acronyms and slang for a given subject. Formal tags will provide an accurate identifier that will resonate across the enterprise. By setting up Managed Metadata administrators, keywords can be reorganized as synonyms for other terms that reside in other Term Sets. This further enhances the tagging suggestions that SharePoint provides. For more information, visit
