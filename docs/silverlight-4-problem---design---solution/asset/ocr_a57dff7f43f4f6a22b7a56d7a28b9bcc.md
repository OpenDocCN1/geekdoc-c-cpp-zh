Notice how once you have a valid UserInformation object you can just access the Profiles collection. In this case, because you are not supporting multiple profiles for each user, you just make use of the first Profile in the collection. If for some reason the user decides not to share his or her journal at all, you will return a null PublicJournalSettings object. The code behind for the public journal page can then redirect the user back to the FitnessTrackerPlus home page if no settings are available for the public journal being requested.

The only other operations that are needed in this DomainService are support for retrieval and creation of any comments associated with the public journal. The expectation is that the code behind will first call the GetPublicJournalSettings method and at that point will have access to not only all of the settings but also the _user_id for the public journal being queried. For this reason, you can make use of the user_id instead of the user_name when actually retrieving the comments. The following code shows the GetJournalComments method, which retrieves all comments associated with a particular user's public journal, as well as the InsertJournalComment, which just simply creates a new comment in the database:

![](bbox=[0.08, 0.37, 0.14, 0.44])

```
public IQueryable<JournalComment> GetJournalComments(int user_id)
{
    return this.Context.JournalComments.Where(e => e.user_id == user_id).OrderByDescending(e => e.entry_date);
}

public void InsertJournalComment(JournalComment journalComment)
{
    this.Context.JournalComments.InsertOnSubmit(journalComment);
}
```

Code snippet JournalService.cs

# User Interface Code Behind

At this point you should have everything to work on the public journal code behind page. You have a lot of work to do here and this page can quickly become very complex, so before diving into the code let's take a quick look at the various things that you need to accomplish as well as the order you should do them in:

+   - Provide a unique URL for accessing the public journal page.
+   - Position the comment DIV elements directly over the associated Silverlight placeholder controls.
+   - Load the public journal settings when a visitor arrives at the page.
+   - Determine what data, if any, should display to the visitor.
+   - Load and display any HTML comments associated with the journal.
+   - Handle the calendar date selection so visitors can view previously recorded entries.
+   - Capture and submit any HTML comments being posted by the visitors.