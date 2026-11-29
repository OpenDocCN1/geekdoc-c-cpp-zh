# # The Command Table

The wizard generated a file named `SimplePackage.vsct`. This is an XML file, and the file extension refers to the acronym coming from the Visual Studio Command Table (VSCT) expression. The schema of the XML file defines the `command table` owned by the package.

The command table is transformed into a binary format during the build process, and is embedded into the package assembly as a resource. During the registration phase, the ID of this resource is put into the registry. When Visual Studio starts, it loads this binary resource information and merges it with the menus of the IDE, including toolbars and context menus. To avoid menu merges every time Visual Studio is launched, the IDE uses a cache mechanism, and carries out the merge process only once for each package.

Listing 6-4 shows the command table of the sample package. All comments placed into the generated file have been removed from this listing to save space. You should read those comments in the generated `.vsct` file because they will help you better understand the structure of the command table.

```
LISTING 6-4: SimplePackage.vsct

<?xml version="1.0" encoding="utf-8"?>
<CommandTable xmlns="http://schemas.microsoft.com/VisualStudio/2005-10-18/CommandTable" xmlns:xs="http://www.w3.org/2001/XMLSchema">
<Extern href="stdidcmd.h"/>
<Extern href="vsshlids.h"/>
<Extern href="msobtnid.h"/>
<Commands package="guidSimplePackagePkg">
<Groups>
<Group guid="guidSimplePackageCmdSet" id="MyMenuGroup" priority="0x0600">
<Parent guid="guidSHLMainMenu" id="IDM_VS_MENU_TOOLS"/>
</Group>
</Groups>
<Buttons>
<Button guid="guidSimplePackageCmdSet" id="cmdidExecuteSimpleCommand"
priority="0x0100" type="Button">
<Parent guid="guidSimplePackageCmdSet" id="MyMenuGroup" />
<Icon guid="imgImages" id="bmpPic1" />
<Strings>
<ButtonText>cmdidExecuteSimpleCommand</ButtonText>
<CommandName>Simple Command</CommandName>
</Strings>
</Button>
</Buttons>
<Bitmaps>
<Bitmap guid="guidImages" href="Resources\\Images_32bit.bmp" />
<usedList>bmpPic1, bmpPic2, bmpPicSearch, bmpPicX, bmpPicArrows</usedList>
</Bitmaps>
</Commands>
```