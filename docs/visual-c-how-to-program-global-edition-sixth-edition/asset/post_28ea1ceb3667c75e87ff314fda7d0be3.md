
We're fortunate to have worked with the dedicated team of publishing professionals at Pearson Higher Education. We appreciate the guidance, wisdom, energy and mentorship of Tracy Johnson, Executive Editor, Computer Science. Kristy Alauru did an extraordinary job recruiting the book's reviewers and managing the review process. Bob Engelhardt did a wonderful job bringing the book to publication.

## Reviewers

The book was scrutinized by academics teaching C# courses and industry C# experts. They provided countless suggestions for improving the presentation. Any remaining flaws in the book are our own.

### Sixth Edition Reviewers

Qian Chen (Department of Engineering Technology: Computer Science Technology Program, Savannah State University), Octavio Hernandez (Microsoft Certified Solutions Developer, Principal Software Engineer at Advanced Bionics), Jose Antonio González Seco (Parliament of Andalusia, Spain), Bradley Ward (College of DuPage) and Lucian Wischik (Microsoft Visual C# Team).

### Fifth Edition Post-Publication Reviewers

To help us prepare to write 6/e, the following academics reviewed 5/e and provided many helpful suggestions: Qian Chen (Savannah State University), Hongmei Chi (Florida A&M University), Kui Du (University of Massachusetts, Boston), James Leasure (Cuyahoga Community College West), Victor Miller (Ramapo College), Gary Savard (Champlain College) and Mohammad Yusuf (New Hampshire Technical Institute).

### Other recent edition reviewers

Douglas B. Bock (MCSD.NET, Southern Illinois University Edwardsville), Dan Crevier (Microsoft), Shay Friedman (Microsoft Visual C# MVP), Amit K. Ghosh (University of Texas at El Paso), Marcelo Guerra Hahn (Microsoft), Kim Hamilton (Software Design Engineer at Microsoft and co-author of Learning UML 2.0), Huanhui Hu (Microsoft Corporation), Stephen Hustedt (South Mountain Community College), James Edward Keyes (Florida Institute of Technology), Narges Kasiri (Oklahoma State University), Helena Kotas (Microsoft), Charles Liu (University of Texas at San Antonio), Chris Lovett (Software Architect at Microsoft), Bashar Lulu (INETA Country Leader, Arabian Gulf), John McInhney (Spatial Intelligence), Microsoft MVP Visual Developer, Visual Basic, Reed Mead (Microsoft Visual Basic MVP, DevCity.net), Anand Mukundan (Architect, Polaris Software Lab Ltd.), Dr. Hamid R. Nemati (The University of North Carolina at Greensboro), Timothy Ng (Microsoft), Akira Onishi (Microsoft), Jeffrey P. Scott (Blackhawk Technical College), Joe Stagner (Senior Program Manager, Developer Tools & Platforms, Microsoft), Erick Thompson (Microsoft), Jesús Ubaldo Quevedo-Torrero (University of Wisconsin-Parkside, Department of Computer Science), Shawn Weisfeld (Microsoft MVP and President and Founder of UserGroup.tv) and Zijiang Yang (Western Michigan University).

As you read the book, we'd sincerely appreciate your comments, criticisms, corrections and suggestions for improving the text. Please address all correspondence to: deitel@deitel.com

We'll report promptly. It was fun writing Visual C# How to Program, 6/e—we hope you enjoy reading it!

Paul Deitel
Harvey Deitel

## About the Authors

Paul Deitel, CEO and Chief Technical Officer of Deitel & Associates, Inc., has over 35 years of experience in computing. He is a graduate of MIT, where he studied Information Technology. Through Deitel & Associates, Inc., he has delivered hundreds of programming courses worldwide to clients, including Cisco, IBM, Boeing, Siemens, Sun Microsystems (now Oracle), Dell, Fidelity, NASA at the Kennedy Space Center, the National Severe Storm Laboratory, NOAA (National Oceanic and Atmospheric Administration), White Sands Missile Range, Rogue Wave Software, SunGard, Nortel Networks, Puma, iRobot, Invensys and many more. He and his co-author, Dr. Harvey Deitel, are the world’s best-selling programming-language textbook/professional book/video authors.

Paul was named as a Microsoft® Most Valuable Professional (MVP) for C# in 2012–2014. According to Microsoft, “the Microsoft MVP Award is an annual award that recognizes exceptional technology community leaders worldwide who actively share their high quality, real-world expertise with users and Microsoft.” He also holds the Java Certified Programmer and Java Certified Developer designations and is an Oracle Java Champion.

![](img/0bb58a0bf8cd9ce396869b1f2d921360_35_0.png)

C# MVP 2012–2014

Dr. Harvey Deitel, Chairman and Chief Strategy Officer of Deitel & Associates, Inc., has over 55 years of experience in the computer field. Dr. Deitel earned B.S. and M.S. degrees in Electrical Engineering from MIT and a Ph.D. in Mathematics from Boston University—he studied computing in each of these programs before they spun off Computer Science programs. He has extensive college teaching experience, including earning tenure and serving as the Chairman of the Computer Science Department at Boston College before founding Deitel & Associates, Inc., in 1991 with his son, Paul. The Deitels’ publications have earned international recognition, with translations published in Japanese, German, Russian, Spanish, French, Polish, Italian, Simplified Chinese, Traditional Chinese, Korean, Portuguese, Greek, Urdu and Turkish. Dr. Deitel has delivered hundreds of programming courses to academic, corporate, government and military clients.

## Acknowledgments for the Global Edition

Pearson would like to thank and acknowledge Komal Atora for contributing to the Global Edition, and Ela Kashyap, Amity University Noida, Siddharth Nair, and Sandeep Singh, Jaypee Institute of Information Technology for reviewing the Global Edition.

This page intentionally left blank

Please read this section before using the book to ensure that your computer is set up properly.

## Font and Naming Conventions

We use fonts to distinguish between features, such as menu names, menu items, and other elements that appear in the program-development environment. Our convention is

- to emphasize Visual Studio features in a sans-serif bold font (e.g., Properties window) and
- to emphasize program text in a fixed-width sans-serif font (e.g., bool x = true).

## Visual Studio 2015 Community Edition

This textbook uses Windows 10 and the free Microsoft Visual Studio 2015 Community edition—Visual Studio also can run on various older Windows versions. Ensure that your system meets Visual Studio 2015 Community edition's minimum hardware and software requirements listed at:

```
https://www.visualstudio.com/en-us/visual-studio-2015-system-requirements-vs
```

Next, download the installer from

```
https://www.visualstudio.com/products/visual-studio-express-vs
```

then execute it and follow the on-screen instructions to install Visual Studio.

Though we developed the book's examples on Windows 10, the examples will run on Windows 7 and higher—with the exception of those in our online Universal Windows Platform (UWP) presentation. Most examples without graphical user interfaces (GUIs) also will run on other C# and .NET implementations—see “If You’re Not Using Microsoft Visual C#...” later in this Before You Begin for more information.

## Viewing File Extensions

Several screenshots in Visual C# How to Program, 6/e display file names with file-name extensions (e.g., .txt, .cs, .png, .exe). You may need to adjust your system’s settings to display file-name extensions. If you’re using Windows 7:

- Open Windows Explorer.
- Press the Alt key to display the menu bar, then select Folder Options... from the Tools menu.
- In the dialog that appears, select the View tab.
- In the **Advanced settings** pane, **uncheck** the box to the left of the text **Hide extensions for known file types**.
- Click **OK** to apply the setting and close the dialog.

If you're using Windows 8 or higher:

- Open File Explorer.
- Click the **View** tab.
- Ensure that the **File name extensions** checkbox is **checked**.

## Obtaining the Source Code

Visual C# How to Program, 6/e's source-code examples are available for download at

```
http://www.pearsonglobaleditions.com/deitel
```

Click the **Examples** link to download the ZIP archive file to your computer—most browsers will save the file into your user account's **Downloads** folder. You can extract the ZIP file's contents using built-in Windows capabilities, or using a third-party archive-file tool such as WinZip (**www.winzip.com**) or 7-Zip (**www.7-zip.org**).

Throughout the book, steps that require you to access our example code on your computer assume that you've extracted the examples from the ZIP file and placed them in your user account's **Documents** folder. You can extract them anywhere you like, but if you choose a different location, you'll need to update our steps accordingly. To extract the ZIP file's contents using the built-in Windows capabilities:

- Open **Windows Explorer** (Windows 7) or **File Explorer** (Windows 8 and higher).
- Locate the ZIP file on your system, typically in your user account's **Downloads** folder.
- Right click the ZIP file and select **Extract All...**
- In the dialog that appears, navigate to the folder where you'd like to extract the contents, then click the **Extract** button.

## Configuring Visual Studio for Use with This Book

In this section, you'll use Visual Studio's **Options** dialog to configure several Visual Studio options. Setting these options is not required, but will make your Visual Studio match what we show in the book's Visual Studio screen captures.

### Visual Studio Theme

Visual Studio has three color themes—**Blue**, **Dark** and **Light**. We used the **Blue** theme with light colored backgrounds to make the book's screen captures easier to read. To switch themes:

- In the Visual Studio **Tools** menu, select **Options...** to display the **Options** dialog.
- In the left column, select **Environment**.
- Select the **Color theme** you wish to use.

Keep the **Options** dialog open for the next step.
