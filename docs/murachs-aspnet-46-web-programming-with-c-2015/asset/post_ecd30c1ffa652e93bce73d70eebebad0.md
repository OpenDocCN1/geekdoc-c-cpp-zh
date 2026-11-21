
## The code-behind file for the Maintenance page

```
public partial class Default : System.Web.UI.Page
{
    ApplicationUserManager userMgr;
    ApplicationRoleManager roleMgr;

    protected void Page_Load(object sender, EventArgs e)
    {
        userMgr =
            Context.GetOwinContext().GetUserManager<ApplicationUserManager>();
        roleMgr =
            Context.GetOwinContext().Get<ApplicationRoleManager>();
    }

    // Select users
    public IQueryable<ApplicationUser> grdUsers_GetData()
    {
        return userMgr.Users;
    }

    public Object dvUsers_GetItem([Control] string grdUsers)
    {
        if (grdUsers == null) return new ApplicationUser();
        return (from u in userMgr.Users
            where u.Id == grdUsers select u).SingleOrDefault();
    }

    // Update user
    public void dvUsers_UpdateItem(string Id)
    {
        ApplicationUser user = (from u in userMgr.Users
            where u.Id == Id select u).SingleOrDefault();
        TryUpdateModel(user);
        user.UserName = user.Email; // assign email to username
        IdentityResult result = userMgr.Update(user);
        if (result.Succeeded) Reload();
    }

    // Insert user
    public void dvUsers_InsertItem()
    {
        ApplicationUser user = new ApplicationUser();
        TryUpdateModel(user);
        user.UserName = user.Email; // assign email to username
        IdentityResult result = userMgr.Create(user);
        if (result.Succeeded) Reload();
    }

    // Delete user
    public void dvUsers_DeleteItem(string Id)
    {
        ApplicationUser user = (from u in userMgr.Users
            where u.Id == Id select u).SingleOrDefault();
        IdentityResult result = userMgr.Delete(user);
        if (result.Succeeded) Reload();
    }
}
```

The next method is the event handler for the Click event of the Add Roles button that’s used to associate a user with one or more roles. This method starts by getting the ID of the user that’s selected in the drop-down list of users. Next, the code loops through the roles in the list box. Then, if a role is selected, it calls the IsInRole method to check that the user isn’t already associated with the role. If the user isn’t associated with the role, the code continues by calling the AddToRole method to add the user to the role.

If a role isn’t selected, the code checks if the selected user is associated with the selected role. If so, the code removes the user from that role. Note that the IsInRole, AddToRole, and RemoveFromRole methods all accept the user ID that’s retrieved from the user drop-down list and the role name that’s retrieved from the Text property of the current list item. Also note that this is just one way that you can maintain the roles that a user is associated with. Another way would be to have one button that adds a user to one or more roles and another button that deletes a user from one or more roles. These two functions have been combined here for simplicity.

The next two methods shown here are helper methods. The ListRoles method is the one you saw in figure 20-15 that’s called by one of the columns in the users GridView control to create a comma-separated list of roles for each user. It accepts a collection of IdentityUserRole objects, which represent users that belong to roles. It gets this collection from the Roles collection of the data bound ApplicationUser object.

The first two statements of the ListRoles method instantiate a new IdentityRole object and a new list of strings. Then, the code loops through all the items in the collection of user roles. Within the loop, the code uses the role ID of the current IdentityUserRole object to get the related IdentityRole object from the role manager’s Role collection. (Like a user, an ID is assigned to a role when it’s created.) That’s necessary because the IdentityUserRole object doesn’t contain the role name. Instead, it contains just the ID of the role and the ID of the user that’s associated with that role. Once the IdentityRole object is retrieved, the code adds the name of the role to the list of strings. Then, when the loop is complete, the code uses the Join method of the string object to convert the role names in the list of strings to a comma-separated value.

The second helper method updates the data that’s displayed on the page by calling the DataBind method of the two GridView controls, the drop-down list, and the list box. As you saw in the first page of this listing, this method is called by the update, insert, and delete methods that are used by the users DetailsView control. It’s also called by the update, insert, and delete methods that are used by the roles DetailsView control.

Finally, the code-behind file ends with the event handler for the PreRender event of both GridView controls. As you know, this code provides for the proper formatting of a GridView control that uses Bootstrap table classes. Note that since this event handler is used by both GridView controls, it starts by getting the control that caused the event to fire. Also note that this code checks that the HeaderRow property of the GridView control isn’t null. That’s necessary because both the GridView controls can be empty.

## The code-behind file for the Maintenance page

```
// Select, update, insert, and delete roles
..
..
//
// Add roles to users
protected void btnAddRoles_Click(object sender, EventArgs e)
{
    string userID = ddlUsers.SelectedValue;
    foreach (ListItem item in lstRoles.Items) {
        // if role is selected and user is not in it, add user to role
        if (item.Selected)
            if (!userMgr.IsInRole(userID, item.Text)) {
                userMgr.AddToRole(userID, item.Text);
            }
        }
        // if role isn't selected and user is in it, remove user from role
        else {
            if (userMgr.IsInRole(userID, item.Text)) {
                userMgr.RemoveFromRole(userID, item.Text);
            }
        }
    }
}
grdUsers.DataBind();
}

// Helper methods
public string ListRoles(ICollection<IdentityUserRole> userRoles)
{
    IdentityRole role;
    var names = new List<string>();

    foreach (var ur in userRoles) {
        role = (from r in roleMgr.Roles
                where r.Id == ur.RoleId select r).SingleOrDefault();
        names.Add(role.Name);
    }
    return string.Join(", ", names);
}

private void Reload()
{
    grdUsers.DataBind();
    grdRoles.DataBind();
    ddlUsers.DataBind();
    lstRoles.DataBind();
}

// Provide for formatting GridView controls with Bootstrap
protected void GridView_PreRender(object sender, EventArgs e)
{
    GridView grd = (GridView)sender;
    if (grd.HeaderRow != null)
        grd.HeaderRow.TableSection = TableRowSection.TableHeader;
}
}
```

## How to customize users

When you run an application that uses the Web Forms template, you can immediately start registering users and the application will remember these users so they can log in and out. That's because, behind the scenes, the application is using the Code First feature of the Entity Framework to create the authentication database the application needs to store and retrieve users. If your application provides for roles, this database can also store and retrieve roles. As you'll learn in the following topics, you can also use Code First to customize this database.

Before going on, you may be interested in knowing how you can look at the tables in the authentication database that's created by Code First. To do that, you can choose View→Server Explorer to display the Server Explorer. Then, you can expand the Data Connections, DefaultConnection, and Tables nodes to see a list of the tables. To see the columns for a table, you can expand the node for that table. And to view the data for a table, you can right-click on the table and select Show Table Data.

## How to use Code First migrations

To customize a database with Code First, you use the Package Manager Console (PMC) to create and run migration files. These files contain C# code to do things like add and drop database tables and columns. Figure 20-17 shows what the PMC looks like and how to open it. Once you've opened the PMC, you can use the commands presented in the table to add custom user data.

This figure shows a procedure for adding a custom BirthDate property to the user data that's stored by an application. The first step is to register a user. Although this step is optional, it will cause the authentication database to be created. Then, when you enable migrations as described in the second step, an InitialCreate migration file that contains the code for creating the authentication database is created. This file can be useful when you're rolling back changes, as you'll see later.

Note that you only have to enable migrations once per application. After you do that, you'll have a Migrations directory with a Configuration.cs file and, optionally, an InitialCreate migration file.

The third step is to add a new property to the ApplicationUser class in the IdentityModels.cs file of the Models directory. An abbreviated version of this class is shown here. This class includes a new DateTime property named BirthDate.

The fourth step is to create a C# migration file by running the Add-Migration command. On this command, you code a name that identifies the data that you're adding. Then, a new migration file that creates a database column for the new property is added to the Migrations directory. Note that the name of this file will include a timestamp like this: 201605262145080_BirthDate.cs.

The fifth step is to update the database by running the Update-Database command. Note that the BirthDate column this step adds will accept null values. That's because the BirthDate property that was added to the ApplicationUser class is a nullable data type.
