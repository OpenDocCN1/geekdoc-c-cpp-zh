Figure 5.3 The input type="search" element with WebKit browser-specific detail and information

Safari currently hijacks the design of the search input, but you can override that with -webkit-appearance: none in your CSS.

# BEGINNER RECIPE:

# Creating Calendar and Time Controls

A common issue web developers have to deal with is how to create calendar widgets that allow the users to pick a date from a calendar so they do not have to enter the date themselves. Creating a widget has always required JavaScript, but that is going to change. In this recipe, you will look at the various new input types that create different calendar controls, and for browsers that do not provide a calendar widget, refer to Chapter 3, where we offer a couple of fallback solutions.

Table 5.6 datetime Input Type Device and Browser Support

| Device | Support |
|---|---|
| Android | * |
| Chrome | * |
| Firefox | * |
| Internet Explorer | * |
| IOS Safari | 5.0+ |
| Opera | 10.0+ |
| Safari | * |

* No calendar widget but text input fallback provided

# input type="datetime"

What will surely become a fan favorite is the new datetime input type. It remains to be seen what some of the major browser vendors will decide to do with this input type, but Opera natively generates a super calendar/date picker widget, as shown in Figure 5.4.

Previously, you would have used JavaScript to provide such a complex control. Because browsers can now handle this, it could allow for integration with other services, such as connecting to your Facebook events calendar or your Outlook calendar.