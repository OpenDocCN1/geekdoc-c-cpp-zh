![](bbox=[0.146, 0.106, 0.646, 0.442])

FIGURE 14-6

Consider some of the other options you have here for the application type:

| OPTION | DESCRIPTION |
| :--- | :--- |
| Dialog based | The application window is a dialog window rather than a frame window. |
| Multiple top-level documents | Documents are displayed as child windows of the desktop rather than child windows of the application as they are with an MDI application. |
| Document/View architecture support | This option is selected by default so you get code built in to support the document/view architecture. If you uncheck this option, the support is not provided and it's up to you to implement whatever you want. |
| Resource language | The drop-down list box displays the choice of languages available that applies to resources such as menus and text strings in your application. |
| Use Unicode libraries | Support for Unicode is provided through Unicode versions of the MFC libraries. If you want to use them, you must check this option. Some functionality in MFC is only available when you elect to use Unicode libraries. |
| Project style | Here you can choose the visual appearance of the application window. Your choice will depend on the environment in which you want to run the application and the kind of application. For example, if your application relates to Microsoft Office, you would select the Office option. |

If you hover the mouse cursor over any of the options in the dialog, a tooltip will be displayed explained what the option does. You can leave the Use Unicode libraries option checked by default. If