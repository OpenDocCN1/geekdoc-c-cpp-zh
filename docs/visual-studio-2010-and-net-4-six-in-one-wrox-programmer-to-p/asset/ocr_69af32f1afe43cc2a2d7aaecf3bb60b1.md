The DropShadowExtender has a few properties to specify how the shadow should be applied for the panel. width lets you set the size of the shadow, which can be Rounded with the specified Radius. Shadow Opacity also can be set. When your panel is movable or resizable, setting the TrackPosition to True will cause the shadow to follow the panel.

DragPanelExtender requires only specifying the DragHandleID property that points to the control that serves as the handle to move the panel.

# Popup Extenders

Two extender controls help you to display pop-up panels (or other pop-up controls) on the page:

+   > PopupControlExtender can be attached to any control in order to open a pop-up window that displays additional content. This pop-up window will probably be interactive and will probably be within an Ajax UpdatePanel, so it will be capable performing complex server-based processing (including postbacks) without affecting the rest of the page.
+   > ModalPopupExtender allows you to display content in an element that mimics a modal dialog box, which prevents the user from interacting with the rest of the page.

When you open the ActControlsSample project, the PopupExtenderSample.aspx page shows you how you can use these controls. This sample uses a PopupControlExtender to display a ListBox filled up with expert names. This is bound to a TextBox so that, when it receives the focus, the ListBox is immediately popped up. Figure 20-26 shows you this situation.

Selecting an item from the ListBox will close the pop-up panel and use the selected expert's name to create the TextBox's content. When you click the Send Message button, a modal pop-up panel is displayed, allowing you to confirm message sending, as shown in Figure 20-27.

![](bbox=[0.09, 0.59, 0.46, 0.87])

![](bbox=[0.5, 0.59, 0.88, 0.87])

FIGURE 20-26: The ListBox is automatically popped up when the TextBox receives the focus

FIGURE 20-27: Modal pop-up panel in the page