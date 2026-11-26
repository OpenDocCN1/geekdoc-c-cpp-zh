```
try
{
    // Check for valid email address
    if (String.IsNullOrEmpty(email))
        throw new MembershipException(MembershipCreateStatus.InvalidEmail);

    // Check to see if this email address already exists
    if (!String.IsNullOrEmpty(GetUserNameByEmail(email)))
        throw new MembershipException(MembershipCreateStatus.
DuplicateEmail);

    // Check to see if this user already exists
    if (GetUser(email, false) != null)
        throw new MembershipException(MembershipCreateStatus.
DuplicateUserName);

    // Check password length
    if (String.IsNullOrEmpty(password) || password.Length <
minRequiredPasswordLength)
        throw new MembershipException(MembershipCreateStatus.
InvalidPassword);

    // Check security question and answer
    if (String.IsNullOrEmpty(passwordQuestion))
        throw new MembershipException(MembershipCreateStatus.
InvalidQuestion);

    if (String.IsNullOrEmpty(passwordAnswer))
        throw new MembershipException(MembershipCreateStatus.InvalidAnswer);

    // At this point all validation checks have passed so create a
    // new user object
    // and ensure that the password is encrypted using one-way SHA1
    // encryption
    UserInformation newUser = new UserInformation
    {
        email_address = email,
        password =
FormsAuthentication.HashPasswordForStoringInConfigFile(password, "SHA1"),
        locked = false,
        create_date = DateTime.Now,
        account_type = (int)AccountTypes.BASIC,
        security_question = passwordQuestion,
        security_answer =
FormsAuthentication.HashPasswordForStoringInConfigFile(passwordAnswer, "SHA1")
    };

    context.UserInformations.InsertOnSubmit(newUser);
}
```