```
<Symbols>
<GuidSymbol name="guidSimplePackagePkg"
    value="{f61159de-acd9-4208-b176-068bf375575c}" />
<GuidSymbol name="guidSimplePackageCmdSet">
    value="{65a60456-eeb9-4227-a8ec-d3529cb4d9f}" />
<IDSymbol name="MyMenuGroup" value="0x1020" />
<IDSymbol name="cmdidExecuteSimpleCommand" value="0x0100" />
</GuidSymbol>
<GuidSymbol name="guidImages" value="{408845d6-7a42-4b88-8d1a-9f023317b71d}" >
    <IDSymbol name="bmpPic1" value="1" />
    <IDSymbol name="bmpPic2" value="2" />
    <IDSymbol name="bmpPicSearch" value="3" />
    <IDSymbol name="bmpPicX" value="4" />
    <IDSymbol name="bmpPicArrows" value="5" />
</GuidSymbol>
</Symbols>
</CommandTable>
```

The .vscf file tells a lot about how Visual Studio is architected, how it solves the coupling of functions (commands), and user interface elements.

+   Commands (actions to execute) are separated from the user interface element triggering the command. The same command can be assigned to different menus and toolbars. They will use the same action.

+   Commands used together can be grouped and simply merged into existing menus by using the command group representation. It is much easier than coupling commands with hosting menus one-by-one.

+   Elements are identified by symbols rather than using explicit values. This makes the coupling less error-prone. Values of symbols must be defined only once, and the VSCT compiler can check for mistyping.

The root element of a .vscf file is the CommandTable element. As you can see, all related elements are defined by the http://schemas.microsoft.com/VisualStudio/2005-10-18/CommandTable namespace. No doubt, the most important element is Commands, because this node defines commands, their initial layout, and behavior.

Any command in the Visual Studio IDE must belong to the IDE itself or to a package. To assign a command to the appropriate (owning) package, the package attribute of the Command element must name the GUID of the corresponding package.

The Commands node can have a few child elements; each has a very specific role.

Group elements define command groups, each of which is a logical set of related commands that visually stand together. In the preceding .vscf file, you have a Group element that holds only a Button. A button represents a piece of a user interface element the user can interact with — in this case, a menu item that can be clicked. The Parent element defines the relationship between elements — for example, the Button element defined earlier is parented in the Group.

Toolbars and menus would be poor without icons to help the user associate a small image with the function. The Bitmap nodes allow defining the visual elements (icons) used in menus.