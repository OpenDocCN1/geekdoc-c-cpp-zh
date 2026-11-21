
## The LoginView control in the Web Forms Designer

![](img/5851b0288f4f8850a77a096ee3768af3_660_0.png)

## The aspx code for the LoginView control

```
<asp:LoginView ID="LoginView1" runat="server">
    <LoggedInTemplate>
        You are logged in<br />
        <asp:LoginStatus ID="LoginStatus1" runat="server" />
    </LoggedInTemplate>
    <AnonymousTemplate>
        You are not logged in<br />
        <asp:LoginStatus ID="LoginStatus2" runat="server" />
    </AnonymousTemplate>
</asp:LoginView>
```

## The LoginView control displayed in a browser

![](img/5851b0288f4f8850a77a096ee3768af3_660_1.png)

## Description

- The LoginView control lets you change what's on the web page depending on whether the user isn't logged in (an anonymous user) or is logged in (an authenticated user).

## The Authentication application

To show how to use forms-based authentication to restrict access to a web application, this topic presents part of a Halloween Store application that we'll refer to as the Authentication application. This application restricts access to all pages in the Maintenance folder to users with admin privileges. In addition, it restricts access to all pages in the MyAccount folder to users who have created an account and logged in.

As you review this application, please keep in mind that the authentication and authorization features don't require any code. That's why the figures that follow show only the pages, the directory structure, the access rules, and the web.config files.

## The pages

Figure 19-14 shows just four pages of the Authentication application, but you can also think of the pages in figures 19-10 through 19-12 as part of this application. For instance, the Forgot Your Password link on the Login page goes to the page in figure 19-11, and the Need to Create a New Account link goes to the page in figure 19-10.

To start this application, the Menu page in the figure contains three links that allow you to perform some tests to make sure that the authentication and authorization features are working correctly. The first link on this page lets the user access an Order page to begin placing an order. When the user clicks on this link, the system tries to authenticate the user by checking whether the user has a cookie with a valid authentication ticket. If so, the user will be authenticated automatically. If not, the user can view the Order page as an anonymous user. Either way, the Order page will be displayed. In other words, this page is available to both anonymous and authenticated users.

The second link on the Menu page lets the user access the MyAccount page where the user can edit settings for his personal account. To be able to access this page, the user must be authenticated. When the user clicks on this link, the system attempts to authenticate the user by checking if the browser has a cookie with a valid authentication ticket. If so, the user will be authenticated automatically and allowed to access the MyAccount page. If not, the user will be redirected to the Login page so he can log in. Once the user supplies a valid user name and password to the Login page, the browser will be redirected to the MyAccount page.

The third link on the Menu page lets users access the Maintenance page that can be used to manage data that's stored in the Categories and Products tables of the database for the web site. To be able to access this page, the user must be authenticated and the user must be associated with the admin role. When the user clicks on this link, the system attempts to authenticate the user by checking if the browser has a cookie with a valid authentication ticket. If so, the user will be authenticated automatically and allowed to access the Maintenance page. If

## The Menu page

![](img/5851b0288f4f8850a77a096ee3768af3_662_0.png)

## The Login page

![](img/5851b0288f4f8850a77a096ee3768af3_662_1.png)

## Description

- The Menu page contains three links. The first lets anonymous users or authenticated users access the Order page. The second lets authenticated users access the MyAccount page. The third lets authenticated users in the admin role access the Maintenance page.
- The Login page is only displayed if the user clicks on the second or third link and the browser doesn't contain a cookie that authenticates the user.
- If the user clicks on the Create A New Account link on the Login page, the CreateUser page is displayed. If the user clicks on the Forgot My Password link on the Login page, the PasswordRecovery page is displayed.

not, the user will be redirected to the Login page so he can log in. Once the user supplies a valid user name and password for a user with admin privileges, the browser will be redirected to the Maintenance page.

On the MyAccount and Maintenance pages, the LoginStatus control lets users log out when they're done. This removes the authentication ticket from the browser. As a result, the application won't remember the user the next time the user attempts to access the application, even if the user has selected the Remember Me check box to store the authentication ticket in a persistent cookie.

## The MyAccount page

![](img/5851b0288f4f8850a77a096ee3768af3_664_0.png)

## The Maintenance page

![](img/5851b0288f4f8850a77a096ee3768af3_664_1.png)

## Description

- The MyAccount page lets a user edit account data. The user must be authenticated, but need not be associated with any role.
- The Maintenance page lets a user maintain data in the Categories and Products tables. The user must be authenticated and must be associated with the admin role.
- The LoginStatus control on these pages lets the user log out when done. This removes the authentication ticket from the browser. As a result, the application won't be able to remember the user the next time the user attempts to access the application.

## The directory structure

Figure 19-15 shows the directory structure for the Authentication application. This shows the App_Data folder that stores the database that's used to store the data about the web site's registered users and their roles. It also shows two directories that store web sites that have restricted access. First, it shows the Maintenance directory, which contains the Maintenance page shown in the previous figure. Second, it shows the MyAccount directory, which contains the MyAccount page shown in the previous figure, along with the ChangePassword page.

In addition, there are three web.config files for this application: one for the root directory, one for the Maintenance directory, and one for the MyAccount directory. The complete listings for these files are shown in figure 19-16.

## The access rules

Figure 19-15 also shows the one access rule for the MyAccount directory. This rule denies access to anonymous users. As a result, only users who are authenticated can access the MyAccount directory.

The Maintenance directory, on the other hand, contains two access rules. The first rule denies access to all users. Then, the second rule allows access to authenticated users who are associated with the admin role. To refresh your memory about how this works, please refer back to figure 19-7.

## The directory structure for the Authentication application

![](img/5851b0288f4f8850a77a096ee3768af3_666_0.png)

## The access rules for the MyAccount directory

![](img/5851b0288f4f8850a77a096ee3768af3_666_1.png)

## Description

- To access the MyAccount or ChangePassword page in the MyAccount directory, the user must be authenticated but doesn't need to be associated with any role.

## The web.config files

Figure 19-16 shows the three web.config files for the Authentication application. When you use the Web Site Administration Tool to create access rules, it automatically creates and modifies these web.config files. As a result, you don't have to edit them manually. However, it's good to have an idea of what's going on under the hood as you use the Web Site Administration Tool.

In addition, once you become familiar with these files, you may find that you prefer to edit or review them manually. But first, you need to understand the XML code that's used by these files to store configuration settings.

To enable forms-based authentication, you can use the mode attribute of the authentication element. This attribute is set to Windows by default to use Windows authentication, but you can set it to Forms to enable forms-based authentication.

Once you've enabled forms-based authentication, you can use the authorization element to deny or allow access to specified users. To deny access to users, you can code a deny element within the authorization element and set the users and roles attributes. To allow access to users, you can code an allow element within the authorization element and set the users and roles attributes. Note that before you can use the roles attribute, you must enable role management. To do that, you set the enabled attribute of the roleManager element to True.

If you want to apply access rules to the root directory for the application, you can code an authorization element within the web.config file in the root directory. However, it's more common to apply access rules to subdirectories of the root directory. In that case, you can code a web.config file for each directory as shown in this figure.
