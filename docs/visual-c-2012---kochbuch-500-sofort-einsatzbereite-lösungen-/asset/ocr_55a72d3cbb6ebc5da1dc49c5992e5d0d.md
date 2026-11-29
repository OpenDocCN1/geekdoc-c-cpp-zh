```
<ColumnDefinition Width="Auto"/>
</Grid.ColumnDefinitions>
```

Der Text:

```
<TextBlock Grid.Column="0" VerticalAlignment="Stretch">
(c) DOKO-Buch/<TextBlock>
```

Die Schaltfläche:

```
<RibbonButton Grid.Column="1" Label="Beenden"
SmallImageSource="Images/arrow_down.png"/>
</Grid>
</RibbonApplicationMenu.FooterPaneContent>
</RibbonApplicationMenu>
</Ribbon.ApplicationMenu>
```

Kommen wir zu den einzelnen Registerkarten:

```
<RibbonTab Header="Registerkarte 1" >
```

Eine Gruppe definieren:

```
<RibbonGroup Header="Gruppe 1">
```

Ein etwas komplexerer Button:

```
<RibbonButton Label="Beschriftung 1" LargeImageSource="Images/printer.png"
ToolTipTitle="ToolTip-Überschrift"
ToolTipImageSource="Images/user.png"
ToolTipDescription="Hier folgt die eigentliche Beschreibung"
ToolTipFooterTitle="Ein zusätzlicher Fusszeilentipp"
ToolTipFooterImageSource="Images/help.png"
ToolTipFooterDescription="
" Hier folgt die Beschreibung" />
```

Auch wenn Sie es mitunter lästig finden, für den unerfahrenen Endanwender sind die kleinen Hilfetexte, die in den Screentips angezeigt werden, meist unentbehrlich. Steuern können Sie die Inhalte über die Attribute ToolTipTitle, ToolTipImageSource, ToolTipDescription, ToolTipFooterTitle, ToolTipFooterImageSource und ToolTipFooterDescription.

Button mit kleinem Bild und Text:

```
<RibbonButton Label="Beschriftung 2"
SmallImageSource="Images/page_paste.png" />
```

Button nur mit Text:

```
<RibbonButton Label="Beschriftung 3" />
```

Button nur mit kleinem Bild:

```
<RibbonButton SmallImageSource="Images/arrow_down.png"
CanAddToQuickAccessToolBarDirectly="True"
Command="ApplicationCommands.Close"/>
</RibbonGroup>
```