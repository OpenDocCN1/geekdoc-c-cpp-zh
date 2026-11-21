```
(commands);
from a visual point of view you can see the
group as the
part of a menu contained between two lines.
The parent of a
group must be a menu. -->
<Groups>
<Group guid="guidMyFirstPackageCmdSet"
id="MyMenuGroup"
priority="0x0600">
<Parent guid="guidSHLMainMenu"
id="IDM_VS_MENU_TOOLS"/>
</Group>
</Groups>
```

```
<!--Buttons section. -->
<!--This section defines the elements the user can
interact with,
like a menu command or a button or a combo box
in a toolbar. -->
<Buttons>
<!--To define a menu group you have to specify
its ID, the
menu, and its display priority. The command
is visible and enabled
by default. If you need to change the
visibility, status, etc.,
you can use the CommandFlag node.
You can add more than one CommandFlag node
e.g.:
<CommandFlag>DefaultInvisible</CommandFl
ag>
<CommandFlag>DynamicVisibility</CommandF
ag>
If you do not want an image next to your
command, remove the Icon
node / -->
<Button guid="guidMyFirstPackageCmdSet"
id="cmdidMyCommand"
priority="0x0100" type="Button">
<Parent guid="guidMyFirstPackageCmdSet"
id="MyMenuGroup" />
<Icon guid="guidImages" id="bmpPic1" />
<Strings>
<ButtonText>My First Package
Command</ButtonText>
</Strings>
</Button>
</Buttons>
```

```
<!--The bitmaps section is used to define the
bitmaps that are used for
the commands.-->
<Bitmaps>
```