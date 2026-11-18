# League Gothic

Figure 9.1. League Gothic

# ACKNOWLEDGEMENT

Figure 9.2. Acknowledgement Medium

We'll now look at how we can embed these fonts and use them to power any of the text on our site, just as if they were installed on our users' machines. While including multiple fonts may improve a site's appearance, it's important that your typography choices don't decimate your site's performance.

# Implementing @font-face

@font-face is one of several CSS at-rules, like @media, @import, @page, and the one we've just seen, @keyframes.

At-rules are ways of encapsulating several rules together in a declaration to serve as instructions to the browser's CSS processor. We saw the @keyframes at-rule in the previous chapter. The @font-face at-rule allows us to specify custom fonts that we can then include with the font-family property in other declaration blocks.

To include fonts using @font-face, you have to:

+   1. load the font file onto your servers in a variety of formats required by all the different browsers
+   
+   2. name, describe, and link to that font in an @font-face rule
+   
+   3. include the font's name in a font-family property value in your CSS, just as you would for system fonts

You already know how to upload a file onto a server, so we'll discuss the details of the various file types in the next section. For now, we'll focus on the second and third steps so that you can become familiar with the syntax of @font-face.