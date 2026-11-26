
![](img/8848800c444aaa5bf129d069a35c3822_49_0.png)

FIGURE 3.4 List of users after adding several new ones

- 2. From the Site Actions drop-down menu, select Site Settings (see Figure 3.5). The Site Settings page appears (see Figure 3.6).

![](img/8848800c444aaa5bf129d069a35c3822_49_1.png)

FIGURE 3.5 Site Actions and Site Settings

FIGURE 3.6 Site Settings

![](img/8848800c444aaa5bf129d069a35c3822_50_0.png)

3. Select People and Groups from the section Users and Permissions. The People and Groups page appears (see Figure 3.7).

FIGURE 3.7 The People and Groups default page

![](img/8848800c444aaa5bf129d069a35c3822_50_1.png)

4. In the New drop-down menu, select Add Users. An empty Grant Permissions window appears (see Figure 3.8).

![](img/8848800c444aaa5bf129d069a35c3822_51_0.png)

FIGURE 3.8 The Grant Permissions window

This group of Team Site Members is described as being able to Grant People Contribute Permissions (refer to Figure 3.7). This is where we add the MyContrib and MyDocLib users.

- 5. Write MyContrib; MyDocLib in the User/Groups box shown in Figure 3.8 and click OK.

Figure 3.9 (on the following page) shows what happens: Users MyContrib and MyDocLib are now listed as the members of the Team Site Members list.

The next actions are to go to Team Site Visitors and add MyReader, and to go to Team Site Owners and add MyAdmin. You do this in exactly the same way described above for the Team Site Members group.

## Getting Familiar with SharePoint Groups

SharePoint groups are made available to solve the administration problem of not wanting to enter every single users' name every time access to something (a Site or a List, for instance) is granted to that user. (Another solution to the same problem is grouping users by the use of an Active Directory group; for more on this, see the end of this hour.)

Imagine if we could not group users. At first, for a small company, everything would be okay. Say that 50 users are given the rights to access a SPF 2010 site by entering the username of each user. But what happens if, one month later, another site is created? And, during this time, two users have left and three new users have arrived in the meantime. We would need to give all 51 users rights to the new site again by entering the names of all 51 users. Add more sites and the manual effort increases.

You might be thinking, that's only manual effort and adding a new site doesn't happen that often. That's true, but when you add 50 users you are going to make a manual error and miss one of them, and if you do, what will be the result? Probably several weeks later, a user will call the hotline saying that she can access sites 1, 2 and 3, but not 4. The other problem is that, when a new user arrives at the company, you need to know which sites to add him to, and you need to go into each site to do so.

Wouldn't it be much easier if you had just one list of users no matter how many sites you have?

That's the main reason for a SharePoint group: It's a place to put users who share the same access rights to one or more SPF 2010 sites. (This is not restricted to sites only, as you will see later.) Now whenever a new site is created, the appropriate SharePoint groups are given access rights to it and not a list of tens (or hundreds) of users individually. If a new user arrives, he is added to the appropriate SharePoint group(s) for her job description.

I sneaked it past you earlier, but you already added users to SharePoint groups when creating users in the “Giving Users Access Rights to the Site” section. Team Site Members, Team Site Visitors, and Team Site Owners are three SharePoint groups created automatically as part of the installation process.

Only Team Site Owners was initially given a member (Administrator) as part of the installation, but all three of these groups were also given (different) access rights to the default site created in the SPF 2010 installation.

In the next section, you will create an additional SharePoint group similar to the Team Site Visitors SharePoint group but with slightly amended rights. When that SharePoint group has been created and given access rights to a particular site, you can add to it the two users we haven’t so far added: MyReaderPlus1 and MyReaderPlus2.

## Creating a New SharePoint Group

In this section, you create a SharePoint group called ReadPlus. To do so, follow these steps:

- 1. In the Team Site Members page (refer to Figure 3.9), click the Groups heading. All the current groups are listed, including a brief description of their rights (see Figure 3.10).

![](img/8848800c444aaa5bf129d069a35c3822_53_0.png)

FIGURE 3.10 Listing of All Groups

- 2. Click New and, in an empty version of the Create Group page (see Figure 3.11), you can fill out the details for the new SharePoint group called ReadPlus. (We are creating a new SharePoint group because we don’t want to use one of the standard SharePoint groups—Team Site Members, Team Site Visitors, and Team Site Owners—for one of our users.)

FIGURE 3.11 The top half of the Add SharePoint Groups page.

![](img/8848800c444aaa5bf129d069a35c3822_54_0.png)

- 3. For our purposes, leave the default values as they are in the second half of the screen and click Create. The group ReadPlus is now listed with the previously created groups (see Figure 3.12). Success!

FIGURE 3.12 A List of All Groups including ReadPlus

![](img/8848800c444aaa5bf129d069a35c3822_54_1.png)

If you click ReadPlus in Figure 3.12, you see that Administrator has automatically become a member of this new SharePoint Group.

## Specifying the Permissions of a SharePoint Group

Currently, you haven't chosen the access rights for the members of this new ReadPlus SharePoint group. Here's how to do that:

- 1. At the Team Site page, click the Site Actions drop-down menus (near the top-left) and select Site Permissions. The Permissions: Team Site page appears (see Figure 3.13).

![](img/8848800c444aaa5bf129d069a35c3822_55_0.png)

FIGURE 3.13 The Site Permissions screen

- 2. Select Permission Levels. This shows a list of the present (default) Permissions Levels: Full Control, Design, Collaborate; Read and Limited Access.

- 3. Select Read. At the bottom of the page that appears, select Copy Permission Level. The Copy Permission Level page appears (see Figure 3.14).

- 4. Fill out the Copy Permission Level “Read” screen, as shown in Figure 3.14.

- 5. Scroll down the page and select a Delete option (Delete Items or Delete Versions). Then, scroll to the bottom of the page and click Create.

FIGURE 3.14 Copying the Read Permission Level

![](img/8848800c444aaa5bf129d069a35c3822_56_0.png)

Now there is a screen listing six different Permission Levels. The final step is to assign the new ReadPlusDelete permission level to the ReadPlus SharePoint Group and give it rights to access the default site.

- 6. Click Team Site. This takes you back to the default site again.

- 7. Click Site Actions > Site Permissions again, and then click Grant Permissions.

- 8. The Grant Permissions screen appears, as shown in Figure 3.15. Fill out the Grant Permissions page as necessary:

- Type ReadPlus in the box.

- Click the arrow next to the person image. (ReadPlus becomes ReadPlus :)

- Select the Grant Users Permission Directly radio button.

- Select ReadPlusDelete.

- 9. Scroll down and click OK.

There's now a new list of those SharePoint groups that can access the Team Site. In addition to those listed in Figure 3.13, there's also the ReadPlus SharePoint group listed with the information that it has the ReadPlusDelete Permission Level.

There's one final thing to do and that is to add the two users MyReaderPlus1 and MyReaderPlus2 to the ReadPlus SharePoint group. I'll leave you alone to do that
