# LISTING 13-8 (continued)

```
{
case 1:
modalView = new MyModalViewController(this, "PageSheet", 0);
modalView.ModalTransitionStyle = UIModalTransitionStyle.CrossDissolve;
modalView.ModalPresentationStyle = UIModalPresentationStyle.PageSheet;
break;
case 2:
modalView = new MyModalViewController(this, "FormSheet", 0);
modalView.ModalTransitionStyle = UIModalTransitionStyle.CoverVertical;
modalView.ModalPresentationStyle = UIModalPresentationStyle.FormSheet;
break;
case 3:
modalView = new MyModalViewController(this, "FullScreen", 500);
modalView.ModalTransitionStyle = UIModalTransitionStyle.PartialCurl;
modalView.ModalPresentationStyle = UIModalPresentationStyle.FullScreen;
break;
}
this.SplitViewController.PresentModalViewController(modalView, true);
}
public void HideModal()
{
this.SplitViewController.DismissModalViewControllerAnimated(true);
}
```

Then add the following line to each button TouchUpInside delegate (in Listing 13-6) to test each modal style:

```
_appd.ShowModal(1); // or 2 or 3
```

Figure 13-10 shows the resulting PageSheet, FormSheet, and FullScreen modal presentation styles.

![](bbox=[0.08, 0.635, 0.96, 0.8])

FIGURE 13-10

# Recognizing Gestures

Touch gestures are an important part of the iPhone and iPad user interface; however, previous versions of the iPhone OS required some programming to react to gestures. iPhone OS 3.2 introduced the six gestures shown in Table 13-4 to simplify the code required to respond to these types of user interactions.