for storing information in which there is no explicit key, but which you want to have in sorted order with quick insertion, lookup, and deletion.

The interface supplied by `set` is almost identical to that of the `map`. The main difference is that the `set` doesn't provide `operator[]()`.

Note that a `set` also supports the C++11 uniform initialization.

Although the standard doesn't state it explicitly, most implementations make the `iterator` of a `set` identical to `const_iterator`, such that you can't modify the elements of the `set` through the `iterator`. Even if your version of the STL permits you to modify `set` elements through an `iterator`, you should avoid doing so because modifying elements of the `set` while they are in the container would destroy the order.

# set Example: Access Control List

One way to implement basic security on a computer system is through access control lists. Each entity on the system, such as a file or a device, has a list of users with permissions to access that entity. Users can generally be added and removed from the permissions list for an entity only by users with special privileges. Internally, the `set` container provides a nice way to represent the access control list. You could use one `set` for each entity, containing all the usernames who are allowed to access the entity.

Here is a `class` definition for a simple access control list:

![](bbox=[0.06, 0.49, 0.1, 0.54])

```
using std::set;
using std::string;
using std::list;
using std::initializer_list;

class AccessList
{
public:
    // Default constructor
    // AccessList()
    //     // Constructor to support C++11 uniform initialization.
    AccessList(const initializer_list<string>& initlist);
    // Adds the user to the permissions list.
    void addUser(const string& user);
    // Removes the user from the permissions list.
    void removeUser(const string& user);
    // Returns true if the user is in the permissions list.
    bool isAllowed(const string& user) const;
    // Returns a list of all the users who have permissions.
    list<string> getAllUsers() const;
protected:
    set<string> m_allowed;
};
```