
- Chapter 14, “Device-Specific Development”—Each iOS device represents a meld of unique, shared, momentary, and persistent properties. These properties include the device’s current physical orientation, its model name, its battery state, and its access to onboard hardware. This chapter looks at the device from its built configuration to its active onboard sensors. It provides recipes that return a variety of information items about the unit in use.

- Chapter 15, “Accessibility”—This chapter offers a brief overview of VoiceOver accessibility to extend your audience to the widest possible range of users. You’ll read about adding accessibility labels and hints to your applications and testing those features in the simulator and on the iOS device.

- Appendix A, “Objective-C Literals”—This appendix introduces new Objective-C constructs for specifying numbers, arrays, and dictionaries.

## About the Sample Code

For the sake of pedagogy, this book’s sample code uses a single main.m file. This is not how people normally develop iPhone or Cocoa applications, or, honestly, how they should be developing them, but it provides a great way of presenting a single big idea. It’s hard to tell a story that requires looking through five or seven or nine individual files at once. Offering a single file concentrates that story, allowing access to that idea in a single chunk.

The examples in this book are not intended as standalone applications. Each is here to demonstrate a single recipe and a single idea. One main.m file with a central presentation reveals the implementation story in one place. Readers can study these concentrated ideas and transfer them into normal application structures, using the standard file structure and layout. The presentation in this book does not produce code in a standard day-to-day best-practices approach. Instead, it reflects a pedagogy that offers concise solutions that you can incorporate into your work as needed.

Contrast this to Apple’s standard sample code, where you must comb through many files to build up a mental model of the concepts that are being demonstrated. Those examples are built as full applications, often involving tasks that are related to but not essential to what you need to solve. Finding just the relevant portions is a lot of work, and the effort may outweigh any gains.

In this book, you’ll find exceptions to this one-file-with-the-story rule: This book provides standard class and header files when a class implementation is the recipe. Instead of highlighting a technique, some recipes offer these classes and categories (that is, extensions to a preexisting class rather than a new class). For those recipes, look for separate .m and .h files, in addition to the skeletal main.m that encapsulates the rest of the story.

For the most part, the examples in this book use a single application identifier: com.sadun.helloworld. This book uses one identifier to avoid clogging up your iOS devices with dozens of examples at once. Each example replaces the previous one, ensuring that your home screen remains relatively uncluttered. If you want to install several examples simultaneously, simply edit the identifier by adding a unique suffix, such as com.sadun.helloworld.table-edits. You can also edit the custom display name to make the app visually distinct. Your Team Provisioning Profile matches every application identifier, including com.sadun.helloworld. This allows you to install compiled code to devices without having to change the identifier; just make sure to update your signing identity in each project’s build settings.

## Getting the Sample Code

You’ll find the source code for this book at github.com/erica/iOS-7-Cookbook on the open-source GitHub hosting site. There you’ll find a chapter-by-chapter collection of source code that provides working examples of the material covered in this book. Recipes are numbered as they are in the book. Recipe 6 in Chapter 5, for example, appears in the 06 subfolder of the C05 folder.

Any project numbered 00 or that has a suffix (like 05b or 02c) refers to material that is used to create in-text coverage and figures. For example, Chapter 9’s 00 – Cell Types project helped build Figure 9-2, showing system-supplied table view cell styles. Normally, we delete these extra projects. Early readers of this manuscript requested that we include them in this edition. You’ll find a half dozen or so of these extra samples scattered around the repository.

## Contribute!

Sample code is never a fixed target. It continues to evolve as Apple updates its SDK and the Cocoa Touch libraries. Get involved. You can pitch in by suggesting bug fixes and corrections as well as by expanding the code that’s on offer. GitHub allows you to fork repositories and grow them with your own tweaks and features and to share them back to the main repository. If you come up with a new idea or approach, let us know. Our team is happy to include great suggestions both at the repository and in the next edition of this book.

## Getting Git

You can download this book’s source code by using the git version control system. Xcode 5 includes robust support for git within the IDE. The git command-line tool is also packaged with the Xcode 5 toolset. Numerous third-party free and commercial git tools are also available.

## Getting GitHub

GitHub (http://github.com) is the largest git-hosting site, with more than 150,000 public repositories. It provides both free hosting for public projects and paid options for private projects. With a custom web interface that includes wiki hosting, issue tracking, and an emphasis on social networking for project developers, it’s a great place to find new code and collaborate on existing libraries. You can sign up for a free account at the GitHub website, where you can also copy and modify the repository for this book or create your own open-source iOS projects to share with others.

## Contacting the Authors

If you have any comments or questions about this book, please drop us an e-mail message at eric@ericasadun.com or rich@liferich.org, or stop by the GitHub repository and contact us there.

## Acknowledgments

### Erica Sadun

This book would not exist without the efforts of Chuck Toporek, who was my editor and whip cracker for many years and multiple publishers. He is now at Ommigroup and deeply missed. There’d be no cookbook were it not for him. He balances two great skill sets: inspiring authors to do what they think they cannot do and wielding the large “reality trout” of whacking’ to keep subject matter focused and in the real world. There’s nothing like being smacked repeatedly by a large virtual fish to bring a book in on deadline and with compelling content.

Thanks go as well to Trina MacDonald (my terrific editor), Chris Zahn (the awesomely talented development editor), and Olivia Basegio (the faithful and rocking editorial assistant who kept things rolling behind the scenes). Also, a big thank you to the entire Addison-Wesley/Pearson production team, specifically Kristy Hart, Betsy Gratner, Kitty Wilson, Anne Goebel, Lisa Stumpf, Gloria Schurick, and Chuti Prasertsith. Thanks also to the crew at Ars Safari for getting my book up in Rough Cuts and for quickly fixing things when technical glitches occurred.

Thanks to Stacey Czarnowski of Studio B, my agency of many years, and to the recently retired Neil Salkind; to tech reviewers Collin Ruffenach, Mike Shields, and Ashley Ward, who helped keep this book in the realm of sanity rather than wishful thinking; and to all my colleagues, both present and former, at TUAW, Ars Technica, and the Digital Media/Inside iPhone blog.

I am deeply indebted to the wide community of iOS developers, including Jon Bauer, Tim Burks, Matt Martel, Tim Isted, Joachim Bén, Aaron Bassi, Roberto Gamboni, John Muchow, Scott Mikolaitis, Alex Schaefer, Nick Penree, James Cuff, Jay Freeman, Mark Montecalvo, August Joki, Max Weisel, Optimo, Nick Borius, Planetbeing, Pyteye, Michael Brennan, Daniel Gard, Michael Jones, Roxxan, MuscleNerd, np011137, UnderPerro, Jonathan Watmough, Youssef Francis, Bryan Henry, William DeMuro, Jeremy Sinclair, Arshad Tayyeb, Jonathan Thompson, Dustin Voss, Daniel Peebles, ChronicProductions, Greg Harstein, Emanuele Vulcano, Sean Heber, Josh Bleacher Snyder, Eric Chamberlain, Steven Troughton-Smith, Dustin Howett, Dick Applebaum, Kevin Ballard, Hamish Allan, Oliver Drobnik, Rod Strougo, Kevin McAllister, Jay Abbott, Tim Grant Davies, Maurice Sharp, Chris Samuels, Chris Greening, Jonathan Willing, Landon Fuller, Jeremy Tregunna, Wil Macaulay, Stefan Haefeneger, Scott Yelich, charlellinder, John Varghese, Andrea Fauniani, J. Roman, jbandes, Artistissimo, Aaron Alexander, Christopher Campbell Jensen, Nico Ameghino, Jon Moody, Julián Romero, Scott Lawrence, Evan K. Stone, Kenny Chan Ching-King, Mathias Ringwald, Jeff Tentschert, Marco Fanciulli, Neil Taylor, Sjoerd van Geffen, Absentia, Nowmat, Emerson Malca, Matt Brown, Chris Foresman, Aaron Trimble, Paul Griffin, Paul Robichaux, Nicolas Haoulin, Anatoli Ulrich (hypocode GmbH), Kristian Glass, Reny “psy” Demarest, Yanik Magnan, ashikase, Shane Zatezalo, Tito Ciruo, Mahipal Rayattha, Jonah Williams of Carbon Five, Joshua Weinberg, bippie, Eric Mock, and everyone at the iPhone developer channels at irc.saurik.com and irc.freenode.net, among many everyone too numerous to name individually. Their techniques, suggestions, and feedback helped make this book possible. If I have overlooked anyone who helped contribute, please accept my apologies for the oversight.
