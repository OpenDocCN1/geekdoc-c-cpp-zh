# The Manage.aspx and ManagePassword.aspx pages of the Web Forms template

![](bbox=[0.15, 0.12, 0.47, 0.46])

![](bbox=[0.5, 0.12, 0.84, 0.53])

# The code for the Click event of the change password button

```
protected void ChangePassword_Click(object sender, EventArgs e)
{
    if (IsValid)
    {
        var manager =
            Context.GetOwinContext().GetUserManager<ApplicationUserManager>();
        var signInManager =
            Context.GetOwinContext().Get<ApplicationSignInManager>();

        IdentityResult result = manager.ChangePassword(
            User.Identity.GetUserId(), CurrentPassword.Text,
            NewPassword.Text);

        if (result.Succeeded) {
            var user = manager.FindById(User.Identity.GetUserId());
            signInManager.SignIn(
                user, isPersistent: false, rememberBrowser: false);
            Response.Redirect("~/Account/Manage?m=ChangePwdSuccess");
        }
        else
            AddErrors(result);
    }
}
```