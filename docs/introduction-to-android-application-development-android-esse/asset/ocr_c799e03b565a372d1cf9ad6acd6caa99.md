# # Working with Raw Files

Your application can also include raw files as part of its resources. For example, your application might use raw files such as audio files, video files, and other file formats not supported by the Android SDK.

> > **Tip**
> > For a full list of supported media formats, have a look at the following Android documentation: http://d.android.com/guide/appendix/media-formats.html.

# ## Defining Raw File Resources

All raw resource files are included in the res/raw directory and are added to your package without further processing.

> > **Warning**
> > All resource filenames must be lowercase and simple (letters, numbers, and underscores only). This also applies to raw file filenames even though the tools do not process these files other than to include them in your application package.

The resource filename must be unique to the directory and should be descriptive because the filename (without the extension) becomes the name by which the resource is accessed.

# ## Using Raw File Resources Programmatically

You can access raw file resources from the res/raw resource directory and any resource from the res/drawable directory (bitmap graphics files or anything not using the <resources> XML definition method). Here is one way to open a file called the_help.txt:

```
```
InputStream iFile =
getResources().openRawResource(R.raw.the_help);
```
```

# ## References to Resources

You can reference resources instead of duplicating them. For example, your application might need to reference a single string resource in multiple string arrays.

The most common use of resource references is in layout XML files, where layouts can reference any number of resources to specify attributes for layout colors, dimensions, strings, and graphics. Another common use is within style and theme resources.

Resources are referenced using the following format:

```
@resource_type/variable_name
```