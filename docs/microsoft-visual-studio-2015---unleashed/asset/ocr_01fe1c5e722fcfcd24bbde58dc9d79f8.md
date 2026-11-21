![](bbox=[0.126, 0.068, 0.878, 0.412])

# FIGURE 18.12 The markup for a Bootstrap navbar.

Figure 18.2 shows specific markup lines highlighted. The following walks you through each of these lines by line number:

+   Line 26—Indicates the <div> contains markup for a navigation bar using the style navbar. The style navbar-fixed-top indicates the given navbar should always be fixed to the top of the page.

+   Line 30—Defines the <div> that contains the header information for the given navbar—in this case, a button (line 32) that will show navigation elements (line 44) and a logo (line 38).

+   Line 32—Used to indicate a button for displaying navigation elements when the page width is small. The navigation elements themselves are referenced by line 44, class="navbar navbar-nav".

The class definition, class="navbar-toggle", indicates that this button should be shown as a toggle button (click to open/close). Toggle buttons for navigation are only shown when the navigation does not fit the width of the screen.

The button itself is rendered as glyphs. These glyphs are defined inside the <span> tags under button. In this case, three icon bars are shown. This is often referred to as a "hamburger" menu. You could, of course, use a different icon of your choosing.

The data-toggle="collapse" and data-target=".navbar-collapse" indicates that the content for the menu when toggled is contained in the element marked with these styles (line 42).

+   Line 38—Represents the logo inside the navbar. This item uses the navbar-brand class to indicate that this item represents the brand for the site. It is also outside the collapsed region; it will therefore stay on