this step simpler if they write out member function calls that are applied to a sample object, like this:

```
Menu main_menu;
main_menu.add_option("Open new account");
// Add more options
int input = main_menu.get_input();
```

Now we have a specific list of member functions.

+   * void add_option(string option);
+   * int get_input() const

What about displaying the menu? There is no sense in displaying the menu without also asking the user for input. However, get_input may need to display the menu more than once if the user provides a bad input. Thus, display is a good candidate for a private member function.

To complete the public interface, you need to specify the constructors. Ask yourself what information you need in order to construct an object of your class. Sometimes you will want two constructors: one that sets all data members to a default and one that sets them to user-supplied values.

In the case of the menu example, we can get by with a single constructor that creates an empty menu.

Here is the public interface:

```
class Menu
{
public:
    Menu();
    void add_option(string option);
    int get_input() const
private:
    ...
};
```

# Step 3 Document the public interface.

Supply a documentation comment for the class, then comment each member function.

```
/**
 * A menu that is displayed on a console.
 */
class Menu
{
public:
    /**
     * Constructs a menu with no options.
     */
    Menu();
    /**
     * Adds an option to the end of this menu.
     * @param option the option to add
     */
    void add_option(string option);
    /**
     * Displays the menu, with options numbered starting with 1,
     * and prompts the user for input. Repeats until a valid input
     * is supplied.
     * @return the number that the user supplied
     */
    int get_input() const;
```