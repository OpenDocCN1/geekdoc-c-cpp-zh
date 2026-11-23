
![](img/a2ee65fa12dec630c30eee1873b57f84_325_0.png)

FIGURE 10-12: Setting up Android deploy

## Versioning Your App

Versioning your app is quite simple. Open your TiApp.xml file and update the version parameter (pointed out in Figure 10-13). This is not exposed in the graphical editor, so you will need to do this by hand. This number will also be used to update your app in the stores.

![](img/a2ee65fa12dec630c30eee1873b57f84_325_1.png)

FIGURE 10-13: Version number in TiApp.xml

Once this is set you are ready to begin building your application.

## BUILDING THE DERBY APP IN TITANIUM

The same patterns explained in the native application chapters are used to develop the Derby Names application, only this time in Titanium. You create the UI, using some of the device features (GPS, Accelerometer), and communicating with the web service you created in Chapter 3.

### Common UI Patterns

This section discusses the basic patterns in mobile applications: standard ways to represent data, make selections, navigation patterns, and display quick alerts to the user.

### Tables

The Table UI element is the standard way to display data.

You can bind JSON objects directly to tables (as long as they have a `title` element):

```
var data = [{title:'Row 1'},{title:'Row 2'}];
var table = Titanium.UI.createTableView({data:data});
win.add(table);
```

Or you can bind arrays of TableViewRow objects. When you create a TableViewRow object you can assign other UI elements to the row as well:

```
function BindTeamsToTable(dataFromService)
{
    var dataToBind = [];
    Ti.API.info(JSON.stringify(dataFromService));
    for (var i=0; i<dataFromService.length; i++)
    {
        var leagueName = dataFromService[i].LeagueName;
        var rowToAdd = Ti.UI.createTableViewRow(
        {
            title: leagueName, // main field to be bound and rendered
            hasChild: true // Show child arrow
        });
        rowToAdd.addEventListener('click', function(){
            teamToSearch = this.title;
            derbyService.getRoster(BindRosterForTeam, teamToSearch);
            tabGroup.setActiveTab(0);
        });
        dataToBind.push(rowToAdd);
    }
    var table = Ti.UI.createTableView({height: 368, top: 0, data: dataToBind});
    win2.add(table);
}
```

If you have large sets of data to bind, this table element will be your go-to UI to display the data to your users.

> The Table UI element is significantly different from the HTML table element, so please don't confuse one with the other. Whereas modern web development frowns upon the use of tables for layout, using tables to display data in mobile applications is commonplace.

### Pickers

The picker UI object illustrates some of the differences between how Titanium generates UI elements for iOS versus Android.

By default, the iOS element represented by this picker is a spinner (a date picker in iOS, whereas in Android the element represented by this picker is, by default, a drop-down. Titanium handles this by adding the usespinner property to the create method for this picker, but here you run the risk of maintaining parity between look and feel inside your app versus look and feel consistent with the OS on which your app is running. Additionally, although you can add custom views to your rows of the picker in Titanium, they will not be rendered on the Android version.

```
var picker = Titanium.UI.createPicker();
var dataToBind = [];
dataToBind[0] = Titanium.UI.createPickerRow({title: 'Nose'});
dataToBind[1] = Titanium.UI.createPickerRow({title: 'Friends'});
//dataToBind[2] = Titanium.UI.createPickerRow({title: 'Friend's Nose'});
//You can't pick this.
picker.add(dataToBind);
```

> You can find more examples in the Kitchen Sink; try running both the iOS version and the Android version simultaneously to see these differences.

Using a picker provides users a uniform way to enter data quickly.

### Navigation (Back Stack) and Tab Groups

In iOS you need to have a back button on a child view. It is not only standard in the OS, it is expected. As stated in the Apple Human Interface Guidelines (http://developer.apple.com/library/ios/#DOCUMENTATION/UserExperience/Conceptual/MobileHIG/UIElementGuidelines/UIElementGuidelines.html):

You can use a navigation bar to enable navigation among different views, or provide controls that manage the items in a view.

Use the title of the current view as the title of the navigation bar. When the user navigates to a new level, two things should happen:

- The bar title should change to the new level's title.
- A back button should appear to the left of the title, and it should be labeled with the previous level's title.

If users can navigate down a path, developers need to provide a simple way of going back up the stack. Additionally, navigation back up the stack may involve persisting state as well, so be sure to account for whether a given view's state needs to be persisted when retracing a user's steps through the navigation stack. In Android, the hardware back button and the OS persist state and the “back stack” for you. That being said, if you have a back button in your UI, make sure that it is not displayed when on an Android device, because it will be considered unnecessary and sloppy.

When using tab groups the standard UI layout differs between iOS and Android. iOS displays tabs inside apps on the bottom. There is generally a black background with some see-through icons, and the tab highlights blue when selected (either the background of the tab or the icon on top). In Android, the tab representation is almost always rendered on the top, with black and gray being the colors used to represent active and inactive. This only goes to further demonstrate the need for the Android and iPhone project subdirectories, to distinguish device-based and OS-specific layouts.

```
var win1 = Titanium.UI.createWindow({
    title: 'Roster',
    backgroundColor:'#fff'
});
var tab1 = Titanium.UI.createTab({
    icon:'KS_nav_views.png',
    title:'Roster',
    window:win1
});
var win2 = Titanium.UI.createWindow({
    title:'Derby Team Names',
    backgroundColor:'#fff'
});
var tab2 = Titanium.UI.createTab({
    icon:'KS_nav_ui.png',
    title:'Team Names',
    window:win2
});
tabGroup.addTab(tab1);
tabGroup.addTab(tab2);
tabGroup.open();
```

First you create your two basic windows, and bind them to tab elements. Once bound, you add those tabs to the group of tabs. This builds your clickable UI for you.

### Modal Forms

Modal forms are most commonly used to break away from your UI while communicating with a third-party source. This could be authenticating with OAuth or OpenID, publishing content to a social network, or anytime you want to lock the UI for the user.

```
var modal = Titanium.UI.createWindow();
modal.open(
modal: true, //Set it as modal
navBarHidden: true, //Hide the UI Chrome
fullscreen: false //Make sure that it isn't rendered full screen.
)
```

The preceding code creates a new modal window. It will show up over top of the current window, and not display any of the standard UI for a window element.

### Alerts

There is a lot to be said for the value of a simple alert modal. Calling one is simple. A straight JavaScript:alert('message'); renders out as an OS native message. That being said, it is best not to have this as the only way to communicate data to app users, because alerts block the UI and prevent things from happening behind the scenes. And queuing multiple, successive alerts can potentially put your UI in a very unmanageable state. Tread with caution.

```
var message = "Greetings Program!";
alert(message);
```

You are also afforded the OptionDialog view for displaying alerts that require a response. The following code snippet shows how to create an alert that requires a response. Setting the cancel property to -1 denotes that there is no cancel action in the list of potential options:

```
var dialog = Titanium.UI.createOptionDialog({
title: 'Trick Question - Did you walk to school, or buy your lunch?',
options: ['Walked to School','Bought my Lunch'],
cancel:-1
});
dialog.show();
dialog.addEventListener('click', function(e) {
// e.index = index of option selected.
});
```

Once you have built your user interface, you will need to bind data to it. The following options show the ways you can get data onto the device.
