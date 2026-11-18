**`:read-write`** Applies to elements whose contents are user-alterable, such as contenteditable components and writable input fields.

Browser support for these attributes is complete in browsers that support the attributes in their form controls; in other words, browsers that support required and pattern also support the associated :valid and :invalid pseudo-classes.

IE8 and earlier lack support for :checked, :enabled, :disabled, and :target. The good news is that IE9 does support these selectors, but not the user-interface selectors. IE10 and IE11 support :indeterminate, :required, and :optional, but not :default, :in-range, :out-of-range, :read-only, or :read-write.

While support is still lacking, JavaScript libraries such as Selectivizr1 can help in targeting these pseudo-classes in Internet Explorer.

# Structural Pseudo-classes

So far, we've seen how we can target elements based on their attributes and states. CSS3 also enables us to target elements based simply on their location in the markup. These selectors are grouped under the heading structural pseudo-classes.2

These might seem complicated right now, but they'll make more sense as we look at ways to apply them later on. These selectors are supported in IE9 and newer, as well as current and older versions of all the other browsers—but not in IE8 and below:

**`:root`** The root element, which is the html element in our HTML files.

**`E:nth-child(n)`** The element E that is the nth child of its parent. The n parameter is explained in the note below.

**`E:nth-last-child(n)`** The element F that is the nth child of its parent E, counting backwards from the last one. 11:nth-last-child(1) would match the last item in any list—this is the same as li:last-child (see the note below).

1 http://selectivizr.com/
2 http://www.w3.org/TR/css3-selectors/#structural-pseudos