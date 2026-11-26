the database. If the two answers match, a random password is generated and encrypted using the SHA1 one-way hash algorithm. Otherwise, the method simply returns null indicating that the user failed to answer the security question correctly. After storing the new password in the database, the unencrypted version of the temporary password is then returned to the caller so that it can be sent to the user.

```
public override string ResetPassword(string username, string answer)
{
    try
    {
        // Ensure that the security answer is correct
        UserInformation currentUser = context.UserInformations.Where(e =>
            e.email_address == username &&
            e.security_answer ==
            FormsAuthentication.HashPasswordForStoringInConfigFile(answer,
            "SHA1")).SingleOrDefault();

        string tempPassword = CreateRandomPassword();

        if (currentUser != null)
        {
            currentUser.password =
            FormsAuthentication.HashPasswordForStoringInConfigFile(tempPassword,
            "SHA1");

            context.SubmitChanges();
            return tempPassword;
        }
    }
    catch (Exception)
    {
    }

    return null;
}

public string CreateRandomPassword()
{
    StringBuilder builder = new StringBuilder();
    Random random = new Random();
    char ch;
    for (int i = 0; i < 5; i++)
    {
        ch = Convert.ToChar(Convert.ToInt32(Math.Floor(26 *
        random.NextDouble() + 65)));
        builder.Append(ch);
        builder.Append(random.Next().ToString()[0]);
    }
    return builder.ToString();
}
```