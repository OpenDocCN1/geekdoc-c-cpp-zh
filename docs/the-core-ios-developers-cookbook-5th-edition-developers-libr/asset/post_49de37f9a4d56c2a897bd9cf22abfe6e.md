
Special thanks go out to my family and friends, who supported me through month after month of new beta releases and who patiently put up with my unexplained absences and frequent howls of despair. I appreciate you all hanging in there with me. And thanks to my children for their steadfastness, even as they learned that a hunched back and the sound of clicking keys is a pale substitute for a proper mother. My kids provided invaluable assistance over the past few months by testing applications, offering suggestions, and just being awesome people. I try to remind myself on a daily basis how lucky I am that these kids are part of my life.

## Rich Wardwell

Although with deadlines mounting I may have versed otherwise, I give my deepest respect and appreciation to Erica for allowing me the honor of participating in the creation of this latest edition of the *Developer's Cookbook*. Through her mentoring and fish slapping, I've learned a great deal and, hopefully, at a minimum, flirted with the high standard that she has set forth.

Without the persistence of Trina MacDonald, our editor, I think I would have given up after the first chapter, screaming into the night. She has directed and encouraged through my frustration with, anxiety about, and ignorance of the book authoring process. I'm also indebted to Olivia Basegio, editorial assistant, and the team of technical editors she expertly arranged and managed. The technical editors' comprehensive efforts resulted in a much better book than we could have ever created on our own, for which I owe a great deal of gratitude: Thank you, Collin Ruffenach, Mike Shields, and Ashley Ward. The production team, including Betsy Gratner and Kitty Wilson, ensured that I appear much more adept at writing than I could ever hope to attain on my own. Many others at Addison-Wesley/Pearson to whom I've never spoken directly had a part; to each I'm immensely thankful for bringing this work to fruition.

A special thanks goes to Bill Moorhead, George Dick, and Daniel Pasco at Black Pixel, who were incredibly understanding as the demands of the book required attention and distraction from my daily responsibilities. It is an honor to work for and with the great folks at Black Pixel.

My parents, Rick and Janet, have been my greatest supporters, encouraging me in all my endeavors, including this one. My in-laws, Steve and Cary, provided a home for us during much of the writing of this book, for which I'm eternally grateful.

Finally, my wife and two children have been the true enablers of this project. I hope to reimburse in full for every honey-do item I neglected and every invite to play that I turned down. Their love and presence made it possible for me to complete this work.

## Endnote

1 No trouts, real or imaginary, were hurt in the development and production of this book. The same cannot be said for countless cans of Diet Coke (Erica) and Diet Mountain Dew (Rich), who selflessly surrendered their contents in the service of this manuscript.

## About the Authors

Erica Sadun is the bestselling author, coauthor, and contributor to several dozen books on programming, digital video and photography, and web design, including the widely popular *The iOS 5 Developer's Cookbook*. She currently blogs at TUAW.com and has blogged in the past at O'Reilly's Mac Devcenter, Lifehacker, and Ars Technica. In addition to being the author of dozens of iOS-native applications, Erica holds a Ph.D. in computer science from Georgia Tech's Graphics, Visualization and Usability Center. A geek, a programmer, and an author, she's never met a gadget she didn't love. When not writing, she and her geek husband parent three geeks-in-training, who regard their parents with restrained bemusement when they're not busy rewiring the house or plotting global dominance.

Rich Wardwell is a senior iOS and Mac developer at Black Pixel, with more than 20 years of professional software development experience in server, desktop, and mobile spaces. He has been a primary developer on numerous top-ranking iOS apps in the Apple App Store, including apps for *USA Today* and Fox News. Rich has served as a technical editor for *The Core iOS 6 Developer's Cookbook* and *The Advanced iOS 6 Developer's Cookbook*, both by author Erica Sadun, as well as many other Addison-Wesley iOS developer titles. When not knee-deep in iOS code, Rich enjoys “tractor therapy” and working on his 30-acre farm in rural Georgia with his wife and children.

## Editor's Note: We Want to Hear from You!

As the reader of this book, you are our most important critic and commentator. We value your opinion and want to know what we're doing right, what we could do better, what areas you'd like to see us publish in, and any other words of wisdom you're willing to pass our way.

You can e-mail or write me directly to let me know what you did or didn't like about this book—as well as what we can do to make our books stronger.

Please note that I cannot help you with technical problems related to the topic of this book, and that due to the high volume of mail I receive, I might not be able to reply to every message.

When you write, please be sure to include this book's title and authors as well as your name and phone or e-mail address. I will carefully review your comments and share them with the authors and editors who worked on the book.

- E-mail: trina.macdonald@pearson.com
- Mail: Trina MacDonald
  Senior Acquisitions Editor
  Addison-Wesley/Pearson Education, Inc.
  75 Arlington St., Ste. 300
  Boston, MA 02116

### Reader Services

Visit our website and register this book at informit.com/register for convenient access to any updates, downloads, or errata that might be available for this book.

## Gestures and Touches

The touch represents the heart of iOS interaction; it provides the core way that users communicate their intent to an application. Touches are not limited to button presses and keyboard interaction. You can design and build applications that work directly with users' gestures in meaningful ways. This chapter introduces direct manipulation interfaces that go far beyond prebuilt controls. You'll see how to create views that users can drag around the screen. You'll also discover how to distinguish and interpret gestures, which are a high-level touch abstraction, and gesture recognizer classes, which automatically detect common interaction styles like taps, swipes, and drags. By the time you finish reading this chapter, you'll have read about many different ways you can implement gesture control in your own applications.

### Touches

Cocoa Touch implements direct manipulation in the simplest way possible. It sends touch events to the view you're interacting with. As an iOS developer, you tell the view how to respond. Before jumping into gestures and gesture recognizers, you should gain a solid foundation in this underlying touch technology. It provides the essential components of all touch-based interaction.

Each touch conveys information: where the touch took place (both the current and previous location), what phase of the touch was used (essentially mouse down, mouse moved, mouse up in the desktop application world, corresponding to finger or touch down, moved, and up in the direct manipulation world), a tap count (for example, single-tap/double-tap), and when the touch took place (through a time stamp).

iOS uses what is called a _responder chain_ to decide which objects should process touches. As their name suggests, responders are objects that respond to events, and they act as a chain of possible managers for those events. When the user touches the screen, the application looks for an object to handle this interaction. The touch is passed along, from view to view, until some object takes charge and responds to that event.

At the most basic level, touches and their information are stored in `UITouch` objects, which are passed as groups in `UIEvent` objects. Each `UIEvent` object represents a single touch event,
