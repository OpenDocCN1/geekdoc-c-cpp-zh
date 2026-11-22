![](bbox=[0.175, 0.165, 0.875, 0.55])

Figure 17-4: Interface Builder editing the .xib file.

Interface Builder is not merely a program that builds graphical user interfaces. As you’ll see, it works with Objective-C to let you build (and automatically create at runtime) both objects for the user interface and the objects that provide the infrastructure for your application.

# XIB Files

Interface Builder was originally developed at NeXT Computer, and the files it created were called nib files, from NeXT Interface Builder. A nib file is a special type of resource file that you use to store the iOS user interface you create with the Interface Builder editor. Originally, a nib file contained binary data — all 1s and 0s — which was rather difficult to read (for humans). xib files are XML versions of the original nib files, and these are the user-interface resource files that the Interface Builder editor uses to store all the information about the user interfaces you create for your applications. However, stored deep inside your finished applications is a .nib file, a compiled version of the .xib file you create and edit with Interface Builder.