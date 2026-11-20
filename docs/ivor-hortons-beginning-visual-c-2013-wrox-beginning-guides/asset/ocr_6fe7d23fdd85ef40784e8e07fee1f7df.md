You can initiate the animation when the How to Play button is clicked:

```
void MemoryTest:MainPage::Show_How_Tapped(Platform::Object^ sender,
    Windows::UI::Xaml::Input::TappedRoutedEventArgs^ e)
{
    HideMessages();
    playButtonTurn->Begin();            // Clear the message area
    playMessage->Opacity = 1;           // Start the animation
}                                       // Show the instructions
```

If you have entered the XAML and code correctly, you should see an interesting effect 5 seconds after you click the button.

# SUMMARY

As I said at the beginning, this chapter is a very brief introduction to programming Windows Store apps. I have had to omit a lot of detail and pick what I think are the features that you need to understand at the outset. My objective with this chapter has been to show that while developing a Windows Store app is not trivial, it’s not that difficult. There’s a lot of code involved — inevitably with Windows — but when you break it down it’s easy to manage. I hope I have given you enough of an insight to delve deeper into writing Windows Store apps.