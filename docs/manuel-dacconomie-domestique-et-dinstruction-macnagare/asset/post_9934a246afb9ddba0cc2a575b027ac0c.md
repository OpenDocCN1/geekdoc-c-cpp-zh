
- 6. From an elevated command prompt, issue the following command:
netdom join SQL-A /domain:contoso.com

- 7. Restart the computer. When the computer restarts, log on as contoso\Administrator and then turn off the computer.

## Prepare a Second Member Server and Join It to the Domain

- 1. Ensure that computer DC is turned on and connected to the network or virtual network to which the second computer is connected.

- 2. Log on to the third computer on which you have installed Windows Server 2008 R2 with Service Pack 1, using the Administrator account and the password Pa$$w0rd.

- 3. Open an elevated command prompt and issue the following commands:
Netsh interface ipv4 set address "Local Area Connection" static 10.10.10.30
Netsh interface ipv4 set dnsservers "Local Area Connection" static 10.10.10.10 primary

- 4. Enter the following command:
netdom renamecomputer %computername% /newname:SQL-B

- 5. Restart the computer and then log on again, using the Administrator account.

- 6. From an elevated command prompt, issue the following command:
netdom join SQL-B /domain:contoso.com

- 7. Restart the computer. When the computer restarts, log on as contoso\Administrator. Turn off the computer.

## Prepare a Third Member Server and Join It to the Domain

- 1. Ensure that computer DC is turned on and connected to the network or virtual network to which the second computer is connected.

- 2. Log on to the third computer that you have installed Windows Server 2008 R2 with Service Pack 1 on using the Administrator account and the password Pa$$w0rd.

- 3. Open an elevated command prompt and issue the following commands:
Netsh interface ipv4 set address "Local Area Connection" static 10.10.10.40
Netsh interface ipv4 set dnsservers "Local Area Connection" static 10.10.10.10 primary

- 4. Enter the following command:
netdom renamecomputer %computername% /newname:SQL-C

- 5. Restart the computer and then log on again using the Administrator account.

- 6. From an elevated command prompt, issue the following command:
netdom join SQL-C /domain:contoso.com

- 7. Restart the computer. When the computer restarts, log on as contoso\Administrator. Turn off the computer.

## Prepare a Fourth Member Server and Join It to the Domain

- 1. Ensure that computer DC is turned on and connected to the network or virtual network to which the second computer is connected.

- 2. Log on to the third computer on which you have installed Windows Server 2008 R2 with Service Pack 1, using the Administrator account and the password Pa$$w0rd.

- 3. Open an elevated command prompt and issue the following commands:
Netsh interface ipv4 set address "Local Area Connection" static 10.10.10.50
Netsh interface ipv4 set dnsservers "Local Area Connection" static 10.10.10.10 primary

- 4. Enter the following command:
netdom renamecomputer %computername% /newname:SQL-D

- 5. Restart the computer and then log on again, using the Administrator account.

- 6. From an elevated command prompt, issue the following command:
netdom join SQL-D /domain:contoso.com

- 7. Restart the computer. When the computer restarts, log on as contoso\Administrator. Turn off the computer.

## Prepare a Computer Running the Server Core Installation Option and Join It to the Domain

- 1. Ensure that computer DC is turned on and connected to the network or virtual network to which the second computer is connected.

- 2. Using the Administrator account and the password Pa$$w0rd, log on to the computer on which you have installed Windows Server 2008 R2 with Service Pack 1 in the Server Core configuration.

- 3. From the Administrator command prompt, enter the following commands:
Netsh interface ipv4 set address "Local Area Connection" static 10.10.10.40
Netsh interface ipv4 set dnsservers "Local Area Connection" static 10.10.10.10 primary

- 4. Enter the following command to configure the computer’s name:
netdom renamecomputer %computername% /newname=SQL-CORE

- 5. Enter the following command to restart the computer:
Shutdown /r /t 5

- 6. Restart the computer and log back on, using the Administrator account.

- 7. Enter the following command to join the computer to the domain:
netdom join SQL-CORE /domain:contoso.com

- 8. Enter the following command to restart the computer:
Shutdown /r /t 5

- 9. Restart the computer. When the computer restarts, log on as contoso\Administrator.
Turn off the computer, using the following command:
Shutdown /s /t 5

## Using the Companion CD

A companion CD is included with this training kit. The companion CD contains the following:

- Practice tests You can reinforce your understanding of the topics covered in this training kit by using electronic practice tests that you customize to meet your needs. You can practice for the 70-462 certification exam by using tests created from a pool of 200 practice exam questions, which give you many practice exams to help you prepare for the certification exam. These questions are not from the exam; they are for practice and preparation.

- An ebook An electronic version (eBook) of this book is included for when you do not want to carry the printed book with you.

> NOTE SAMPLE SQL SERVER 2012 DATABASES
> The practices in this book rely on two sample databases: AdventureWorks2012 and AdventureWorksDW2012. You can download these databases for your use from the book’s companion content page at http://go.microsoft.com/FWLink/?LinkID=251256.

### How to Install the Practice Tests

To install the practice test software from the companion CD to your hard disk, perform the following steps:

- 1. Insert the companion CD into your CD drive and accept the license agreement. A CD menu appears.

**NOTE IF THE CD MENU DOES NOT APPEAR**
If the CD menu or the license agreement does not appear, AutoRun might be disabled on your computer. Refer to the Readme.txt file on the CD for alternate installation instructions.

- 2. Click Practice Tests and follow the instructions on the screen.

### How to Use the Practice Tests

To start the practice test software, follow these steps:

- 1. Click Start, All Programs, and then select Microsoft Press Training Kit Exam Prep.

A window appears that shows all the Microsoft Press training kit exam prep suites installed on your computer.

- 2. Double-click the practice test you want to use.

When you start a practice test, you choose whether to take the test in Certification Mode, Study Mode, or Custom Mode:

- **Certification Mode** Closely resembles the experience of taking a certification exam. The test has a set number of questions. It is timed, and you cannot pause and restart the timer.

- **Study Mode** Creates an untimed test during which you can review the correct answers and the explanations after you answer each question.

- **Custom Mode** Gives you full control over the test options so that you can customize them as you like.

In all modes, the user interface when you are taking the test is basically the same but with different options enabled or disabled, depending on the mode.

When you review your answer to an individual practice test question, a “References” section is provided that lists where in the training kit you can find the information that relates to that question and provides links to other sources of information. After you click Test Results to score your entire practice test, you can click the Learning Plan tab to see a list of references for every objective.

## How to Uninstall the Practice Tests

To uninstall the practice test software for a training kit, use the Program And Features option in Windows Control Panel.

## Acknowledgments

A book is put together by many more people than the authors whose names are listed on the cover page. We'd like to express our gratitude to the following people for all the work they have done in getting this book into your hands: Karen Szall, bob Taylor, Carol Whitney, Kerin Forsyth, and Lucie Haskins.

## Errata & Book Support

We've made every effort to ensure the accuracy of this book and its companion content. Any errors that have been reported since this book was published are listed on our Microsoft Press site at oreilly.com:

http://go.microsoft.com/FWLink/?Linkid=251255

If you find an error that is not already listed, you can report it to us through the same page.

If you need additional support, email Microsoft Press Book Support at mspinput@microsoft.com.

Please note that product support for Microsoft software is not offered through the addresses above.

## We Want to Hear from You

At Microsoft Press, your satisfaction is our top priority, and your feedback our most valuable asset. Please tell us what you think of this book at:

http://www.microsoft.com/learning/booksurvey

The survey is short, and we read every one of your comments and ideas. Thanks in advance for your input!

## Stay in Touch

Let's keep the conversation going! We're on Twitter. http://twitter.com/MicrosoftPress.
