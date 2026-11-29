![](bbox=[0.32, 0.09, 0.59, 0.15])

Figure 4-2 Set the tag for any view in IB’s Attributes inspector.

Tags are arbitrary. The only “reserved” tag is 0, which is the default property setting for all newly created views. It’s up to you to decide how you want to tag your views and which values to use. You can tag any instance that is a child of UIView, including windows and controls. So if you have many buttons and switches, adding tags helps tell them apart when users trigger them. You can add to your callback methods a simple switch statement that looks at the tag and determines how to react.

Apple rarely tags subviews. The only instance we have ever found of view tagging has been in UIAlertViews, where the buttons use tags of 1, 2, and so forth, but it has been several years since that happened. (Apple probably left this tagging in there as a mistake.) If you worry about conflicting with Apple tags, start your numbering at 10 or 100, or some other number higher than any value Apple might use.

# Using Tags to Find Views

Tags let you avoid passing user interface elements around your program by making them directly accessible from any parent view. The viewWithTag: method recovers a tagged view from a child hierarchy. The search is recursive, so the tagged item need not be an immediate child of the view in question. You can search from the window with [window viewWithTag:101] and find a view that is several branches down the hierarchy tree. When more than one view uses the same tag, viewWithTag: returns the first item it finds.

The only challenge about using viewWithTag: is that it returns a UIView object. This means you often have to cast it to the proper type before you can use it. For example, you can retrieve a label and set its text like this:

```
UILabel *label = (UILabel *)[self.view window viewWithTag:101];
label.text = @"Hello World";
```

# Recipe: Naming Views by Object Association

Although tagging offers a handy approach to identifying views, some developers may prefer to work with names rather than numbers. Using names adds an extra level of meaning to your view identification schemes. Instead of referring to “the view with a tag of 101,” a switch named Ignition Switch can describe its role and add a level of self-documentation missing from a plain number:

```
// Toggle switch
UISwitch *sw = [self.view viewNamed:@"Ignition Switch"];
[sw setOn:YES isOn];
```