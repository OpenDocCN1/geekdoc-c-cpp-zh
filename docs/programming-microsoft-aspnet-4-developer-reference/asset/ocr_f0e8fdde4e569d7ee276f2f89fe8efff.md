A `PostBackTrigger` component causes referenced controls inside an `UpdatePanel` control to perform regular postbacks. These triggers must be child elements of the affected `UpdatePanel`.

The `PostBackTrigger` object doesn't support the `EventName` property. If a control with that name is causing the form submission, the ASP.NET AJAX client script simply lets the request go as usual. The ASP.NET runtime then figures out which server postback event has to be raised for the postback control by looking at its implementation of `IPostBackEventHandler`.

> **Note** When should you use a `PostBackTrigger` component to fire a full postback from inside an updatable panel? If you need, say, a button to refresh a given panel, why not list the `Click` event of the button as an asynchronous trigger and leave the button outside the panel?
> 
> Especially when complex and templated controls are involved, it might not be easy to separate blocks of user interface in distinct panels and single controls. So, the easiest, and often the only, solution is wrapping a whole block of user interface in an updatable panel. If a single control in this panel needs to fire a full postback, you need to use the `PostBackTrigger` component.

# Giving Feedback to the User

The mechanics of the asynchronous postback keeps the displayed page up and running. So having the computer engaged in a potentially long task might be problematic. Will the user resist the temptation of clicking that button over and over again? Will the user patiently wait for the results to show up? Finally, will the user be frustrated and annoyed by waiting without any clue of what’s going on? After all, if the page is sustaining a full postback, the browser itself normally provides some user feedback that this is happening. Using ASP.NET AJAX, the callback doesn’t force a browser-led postback and the browser’s visual feedback system is not called upon to inform the user things are happening.

The continuous experience raises new issues. Feedback should be given to users to let them know that an operation is taking place. In addition, user-interface elements should be disabled if the user starts new operations by clicking on the element. ASP.NET AJAX supplies the `UpdateProgress` control to display a templated content while any of the panels in the page are being refreshed.

# The UpdateProgress Control

The `UpdateProgress` control is designed to provide any sort of feedback on the browser while one or more `UpdatePanel` controls are being updated. If you have multiple panels in the page, you might want to find a convenient location in the page for the progress control or, if possible, move it programmatically to the right place with respect to the panel being updated. You can use cascading style sheets (CSS) to style and position the control at your leisure.