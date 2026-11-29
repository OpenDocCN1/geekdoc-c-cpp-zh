After you run the application for a while and check all of the user elements, it's time to check under the hood. Look into the registry and make sure all of the registry entries are as you expect them to be. Verify the locations of files and ensure that every file is in the appropriate place.

# Testing the Uninstall Process

Applications written for Windows 2000/XP have to uninstall just as well as they install. In fact, Microsoft raised the bar on Windows XP uninstall capability as part of the Windows XP logo program (no more left over pieces allowed). So, the next testing phase is to uninstall the application. In most cases, you won't see any problems with the application during the uninstall process; however, you'll sometimes find that appearances can be deceiving, so it pays to check further.

Make sure the installation program removes the application directory and that all files associated with the application are gone. You'll also want to check that shared files are still available to other applications that may need them. Open RegEdit and verify that all of the application's registry entries are gone. Look for little problems like Start menu entries that uninstall may not have removed.

# Problems with the Microsoft Windows Installer

MSI is a new product, which means there's a good chance that all of the bugs aren't worked out yet. Microsoft recognizes this fact and has included a list of bugs they know about in the Visual Studio Installer README file that accompanies the SDK. Make sure you read this file before you begin the installation process, because there are some significant limitations to this product. You may find, in rare cases at least, that one or more of these limitations will prevent you from using the MSI in its current state. However, the MSI file format is the wave of the future, and you should begin making the change sooner rather than later.

# Non-Windows 2000 Support

Just how much this problem affects you as a developer depends, in most cases, on what type of installation package you need to create. Windows 2000/XP ships with MSI support. Microsoft has stated that MSI is the preferred installation method for this new platform. You can also get MSI support for Windows 9x and Windows NT machines, since Microsoft would prefer that you use this new technology for these older machines as well. However, since this support is unlikely to appear on older machines any time soon, you'll always have to include the MSI redistributable files with any shrink wrap software package you create. (MSI should become part of Windows Update eventually, which will ensure that most users get it installed on their machines.)

This situation creates two problems. First, any installation program you create will have to check for MSI support on the host machine and either fail gracefully if the support isn't present or offer to install the required support. Part of the reason for using MSI is to reduce installation program complexity, yet the fact that MSI is new means that you may actually increase application complexity in the short term.

The second problem is one of support. Users already complain that installation programs are too difficult to understand and use. Microsoft is very aware of this problem. They've done everything possible to decrease installation program complexity during the last few years. Yet, there always seems to be a glitch in installation that keeps the user from getting the application installed on his or her computer. Using MSI means adding complexity to the