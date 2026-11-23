# The defaultbigger Style

```
prototype template;
define style defaultbigger;
parent=styles.htmlblue;
class fonts
"Fonts used in the default style' /
TitleFont2 = ("<sans-serif>, Helvetica, sans-serif",5,bold italic)
TitleFont = ("<sans-serif>, Helvetica, sans-serif",6,bold italic)
"StrongFont" = ("<sans-serif>, Helvetica, sans-serif",5,bold)
EmphasisFont = ("<sans-serif>, Helvetica, sans-serif",4,italic)
FixedEmphasisFont = ("<monospace>, Courier, monospace",3,italic)
FixedStrongFont = ("<monospace>, Courier, monospace",3,bold)
FixedHeadingFont = ("<monospace>, Courier, monospace",3)
BatchFixedFont = ("SAS Monospace",<monospace>, Courier, monospace",3)
FixedFont = ("<monospace>, Courier",3)
headingEmphasisFont = ("<sans-serif>, Helvetica,
sans-serif",5,bold italic)
headingFont = ("<sans-serif>, Helvetica,
sans-serif",5,bold)
docFont = ("<sans-serif>, Helvetica, sans-serif",5);
end;
run;
```