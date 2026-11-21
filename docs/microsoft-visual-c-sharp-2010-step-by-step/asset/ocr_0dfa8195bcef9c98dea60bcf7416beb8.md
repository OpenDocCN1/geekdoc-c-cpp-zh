> Note Write-only properties are useful for secure data such as passwords. Ideally, an application that implements security should allow you to set your password but should never allow you to read it back. When a user attempts to log in, he can provide the password. A login method can compare this password with the stored password and return only an indication of whether they match.

# Property Accessibility

You can specify the accessibility of a property (public, private, or protected) when you declare it. However, it is possible within the property declaration to override the property accessibility for the get and set accessors. For example, the version of the ScreenPosition structure shown here defines the set accessors of the X and Y properties as private. (The get accessors are public, because the properties are public.)

```
struct ScreenPosition
{
    ...
    public int X
    {
        get { return this.x; }
        private set { this.x = rangeCheckedX(value); }
    }

    public int Y
    {
        get { return this.y; }
        private set { this.y = rangeCheckedY(value); }
    }

    ...
    private int x, y;
}
```

You must observe some rules when defining accessors with different accessibility from one another:

+   You can change the accessibility of only one of the accessors when you define it. It wouldn’t make much sense to define a property as public only to change the accessibility of both accessors to private anyway!

+   The modifier must not specify an accessibility that is less restrictive than that of the property. For example, if the property is declared as private, you cannot specify the read accessor as public. (Instead, you would make the property public and make the write accessor private.)