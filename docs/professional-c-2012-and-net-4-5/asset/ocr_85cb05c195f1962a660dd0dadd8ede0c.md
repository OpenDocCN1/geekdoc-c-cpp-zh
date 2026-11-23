# CurrentCulture and CurrentUICulture

When you set cultures, you need to differentiate between a culture for the user interface and a culture for the number and date formats. Cultures are associated with a thread, and with these two culture types, two culture settings can be applied to a thread. The Thread class has the properties CurrentCulture and CurrentUICulture. The property CurrentCulture is for setting the culture that is used for formatting and sort options, whereas the property CurrentUICulture is used for the language of the user interface.

Users can change the default setting of the CurrentCulture by using the Region and Language options in the Windows control panel (see Figure 28-3). With this configuration, it is also possible to change the defaults for the number format, the time format, and the date format for the culture.

The CurrentUICulture does not depend on this configuration. The CurrentUICulture setting varies according to the language of the operating system. Other languages can be added from the Add Languages setting in the control panel, as shown in Figure 28-4.

![](bbox=[0.48, 0.08, 0.88, 0.43])

![](bbox=[0.1, 0.5, 0.75, 0.86])