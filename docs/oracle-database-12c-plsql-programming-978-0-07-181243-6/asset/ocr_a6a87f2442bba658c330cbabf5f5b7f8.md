For now, we will focus only on the password portions of the profile. Type the following at a SQL prompt:

```
CREATE PROFILE human_analyst
  password_life_time   90
  password_grace_time   7
  password_reuse_max    0
  password_lock_time   unlimited
  failed_login_attempts  6
  password_verify_function pwf_12c;
```

Most of these parameters accept the word unlimited as input; however, I strongly recommend that you never use the unlimited argument, except in the PASSWORD_LOCK_TIME parameter.

Here is a list of each parameter and the meaning of its input variable:

+   - PASSWORD_LIFE_TIME How long the password will live, in days, without requiring a change
+   - PASSWORD_GRACE_TIME How many extra days the user is given to change a password
+   - PASSWORD_REUSE_MAX How many times a user is allowed to reuse a password
+   - PASSWORD_LOCK_TIME How long, in days, the account will be locked
+   - PASSWORD_LOGIN_ATTEMPTS How many incorrect password attempts are allowed
+   - PASSWORD_VERIFY_FUNCTION The function you use to determine password strength

In the previous example of the human_dba and human_analyst profiles, users are allowed only 90 days between password changes, plus a 7-day grace period. They cannot reuse a password, and their account will be permanently locked if they fail more than six times to authenticate. Finally, the password verification function named PWVF_12C is used to validate password strength.

# Generating Random Passwords

When establishing password requirements, there's a fine line between locking down users too much and locking them down just enough. You must discover your company's needs and lock down your environment appropriately. You would face a backlash from your users if you were to require them to maintain passwords that look like this:

```
UDI_iUU; 744( = $U4W%@/AYB-X^B_E=.
```

However, a password like this one is very strong and would be appropriate for nonhuman accounts.

The following example shows how to put together a simple password verification function. This program is written in workable chunks, which is the approach you should take in all of your programming.

The Oracle-supplied package dbms_random supplies pretty good randomization, but its default seed value does not generate truly random strings. Therefore, you need to set the seed value to something unique in order to produce millions of unique strings. Issuing the following query demonstrates a possible seed value:

```
SQL> SELECT TO_CHAR (systimestamp )
     2   || sys_context( 'USERENV', 'SID' )
     3   sys_context( 'USERENV', 'INSTANCE' ) my_seed
     4  FROM dual;
```