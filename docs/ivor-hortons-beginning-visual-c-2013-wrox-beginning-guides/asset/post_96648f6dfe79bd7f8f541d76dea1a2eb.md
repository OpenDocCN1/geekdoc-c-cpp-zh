
-->
<DoubleAnimation From="1" To="90"
                 Duration="00:00:3" BeginTime="00:00:5"
                 Storyboard.TargetName="buttonRotate"
                 Storyboard.TargetProperty="Angle"
                 AutoReverse="True" />
<!-- The easing function determines how the animation operates.
This particular easing function defines an elastic animation
by its springiness and the number of oscillations.
-->
<DoubleAnimation.EasingFunction>
<!-- This function specifies how the Angle property value
changes.
-->
<ElasticBase Oscillations="5" Springiness="1"
             EasingMode="EaseOut" />
</DoubleAnimation.EasingFunction>
</DoubleAnimation>
</Storyboard.Resources>
<Button Content="How to Play" FontSize="20" Foreground="Red"
        Background="Gray" BorderBrush="Black" Height="90" Width="150"
        HorizontalAlignment="Center" Tapped="Show_How_Tapped">
<!-- This defines a transform that applies to the button -->
<Button.RenderTransform>
<RotateTransform x:Name="buttonRotate" />
</Button.RenderTransform>
</Button>
</StackPanel>
</Grid>

You start the animation in C++ by calling the Begin() function for the StoryBoard object that you can reference through its handle, playButtonTurn. The value of the StoryBoard.TargetName attached property in the DoubleAnimation element identifies the transform to which the child animation applies. This is the name for the RotateTransform for the button. The From and To property values in the DoubleAnimation element specify the range over which the Angle property for the RotateTransform will be varied. Here it's from 1 to 90 degrees. The Angle property is identified by the value of the StoryBoard.TargetProperty attached property. Specifying AutoReverse as "True" for the DoubleAnimation element causes the animation to execute first forward, then in reverse. The Duration property value applies to both.

The algorithm of the DoubleAnimation applies to a property is defined by an easing function. There are several elements that define easing functions and the corresponding WinRT types are in the Windows::UI::Xaml::Media::Animation namespace. My choice is ElasticBase. This has a Springiness property that determines the springiness of the animation. The larger the value for this, the more elastic the animation is. The oscillations property value is the number of oscillations in the animation. Other easing functions include BounceEase, CubicEase, QuarticBase, QuinticBase, and SineBase.

You can initiate the animation when the How to Play button is clicked:

```
void MemoryTest::MainPage::Show_How_Tapped(Platform::Object^ sender,
    Windows::UI::Xaml::Input::TappedRoutedEventArgs^ e)
{
    HideMessages();
    playButtonTurn->Begin();            // Clear the message area
    playMessage->Opacity = 1;           // Start the animation
}                                       // Show the instructions
```

If you have entered the XAML and code correctly, you should see an interesting effect 5 seconds after you click the button.

## SUMMARY

As I said at the beginning, this chapter is a very brief introduction to programming Windows Store apps. I have had to omit a lot of detail and pick what I think are the features that you need to understand at the outset. My objective with this chapter has been to show that while developing a Windows Store app is not trivial, it’s not that difficult. There’s a lot of code involved — inevitably with Windows — but when you break it down it’s easy to manage. I hope I have given you enough of an insight to delve deeper into writing Windows Store apps.

## WHAT YOU LEARNED IN THIS CHAPTER

| TOPIC | CONCEPT |
| :--- | :--- |
| Windows Store apps | A Windows Store app is targeted at tablets or desktop PCs running Windows 8 and executes in a sandbox that limits access to resources in the environment. |
| Windows Runtime (WinRT) | WinRT is the Windows API for Windows Store apps. It is an object-oriented API that is language neutral, and WinRT objects are COM objects. WinRT objects are reference counted. |
| C++/CX | C++/CX is a set of Microsoft-specific extensions to standard C++ that make it easier to work with the WinRT. C++/CX includes the ability to define class types that are compatible with WinRT, and to define handle types that store handles to ref class objects. |
| XAML | XAML is a language for specifying the user interface in a Windows Store app. When an application is compiled, code is generated that creates the UI elements defined by the XAML. |
| XAML elements | A XAML element is defined by a start tag and an end tag or by a start-end tag. A XAML element can contain other elements called child elements. Start and end tags for XAML elements must not overlap. The start and end tags for a child element must both be between the start and end tags of the parent. |
| XAML files | A XAML file comprises a set of nested XAML elements with a single root element. Each page in the UI for a Windows Store app is defined by a separate XAML file. |

## Symbols & Num

- & (ampersand)
- address of operator, 147
- bitwise operator, 67–68
- lvalues and rvalues and, 169, 170
- as menu shortcut, 644
- && (ampersands)
- AND operator, 101
- rvalue references and, 170
- = (assignment operator), 92
- * (asterisks)
  - declaring pointers and, 146, 222
  - indirection operator, 148
- | (bitwise OR operator), 68–69
- :: (colons)
  - namespaces and, 32
  - scope resolution operator, 183, 332
- -> (direct member selection operator), 336
- ... (ellipsis)
  - exception declarations and, 232
  - in function definitions, 204
- == (equal to operator)
  - basics of, 92
  - CBox objects and, 388–389
  - comparing variables and constants
    - and, 94
- ^ (hat symbol)
  - ref class objects and, 835
- ++ (increment operator), 59–60, 349–350
- -> (indirect member selection operator), 276, 835
- . (member selection operator), 269, 334
- || (OR operator), 101–102
- () (parentheses)
  - () operator, 489
  - around dereferenced pointers, 275–276
  - expressions between, 259–260
  - extract() function and, 261–262
  - overriding operator precedence and, 63
  - sizeof operator and, 155
  - std::min and std::max and, 696
- :: (scope resolution operator), 77–78, 80
- ; (semicolons)
  - assignment statements and, 52
  - declarations and, 40, 146
  - else keywords and, 98
  - function prototypes and, 185
  - if statements and, 93
  - for loops and, 113
  - macros and, 799
- // (slashes)
  - comments and, 31
  - start and end tags and, 838
- , (commas)
  - initializing arrays and, 134, 138
  - in numbers, 41
- -->, XAML comments and, 838
- <!--, XAML comments and, 838
- { } (curly braces)
  - case statements and, 106
  - if statements and, 94
  - if-else statements and, 99
  - initializing arrays and, 134, 138
- [] (square brackets)
  - deleting arrays and, 165, 168
  - function pointer array elements
    - and, 227
  - as subscript operator, 410
- _ (underscore), variable names and, 38
- /* and */, comments and, 31
- ~ operator (bitwise NOT operator), 70
- <> (angled brackets) header files and, 31
- ! operator, 102
- < operator
  - CBox objects and, 387
  - overloading, 332
- ^ operator (bitwise exclusive OR), 69–70
- << operator (bitwise shift), 70–71
- >> operator (bitwise shift), 70–71
- != operator, CBox objects and, 388
- <= operator, CBox objects and, 387
- > operator, comparing strings and, 417
- + operator, concatenating strings with, 407, 409
- += operator, concatenating strings with, 409
- -- operators, 349–350

## A

- pair<K,T> allocator type, 482
- allocator<T> type, 482
- abstract classes, 462–465
- access control
  - in classes, basics of, 280
  - inheritance and, 437–440, 446–447
- accumulate() algorithm, 556–557
- accumulate() template function, 514
- Add Member Variable Wizard, 394, 650–654, 765–766, 782, 783
- Add New Item dialog, 29
- addition operators, overloading, 345–348
- addresses
  - pointer arithmetic and, 157–158
  - returning from functions, 208–209
- address-of operator
  - & (ampersand), 145
- AddSegment() function
  - drawing curves and, 700–701
  - implementing, 702
- algorithms, 488–489, 564–566
- alignment
  - when creating triangles, 853
  - when printing, 823
- allocators, 482
- AND operator (&&), 101
- animate controls, 749
- animation, transitions and, 876–879
- append() function, strings and, 411
- application class
  - MFC, 626–627
  - Windows programming and, 606
- Application Type option (MFC Application Wizard), 619–620
- Application Wizards. See also MFC Application Wizard
  - output, 618
  - printing and, 811, 817
  - serialization and, 794, 796
- A Simple Program (example) and, 27–31
- various, 584
- applications
  - basics of writing, 2
  - console (See console applications)
  - desktop, 3–6
  - MDI, creating, 633–635
  - MFC, creating, 618–619
  - SDI, creating, 619–623 (See also MFC Application Wizard output)
  - Windows, creating and executing, 20–22
- Arc() function, 672–673
- Area() function, 272
- arguments. See also functions, passing arguments to
  - defined, 180
  - function arguments, omitting, 228–229
  - passed to WindowProc() function, 600
  - pointers to functions as, 225–226
  - type arguments, using containers and, 536
- arithmetic expressions, in assignment statements, 34
- arithmetic operations
  - basics of, 52–53
  - calculating results, 56–57
  - const keyword, 55
  - constant expressions, 55
  - displaying results, 57
