You can clearly recognize the class attributes such as editor-label, editor-field, text-box, single-line, and so on.

# Metadata Attributes

Earlier in this chapter in Table 18-1, you saw a few data annotation attributes that provide validation metadata to a model. MVC provides data annotations that provide metadata for rendering a view. MVC 2 introduced many new metadata types. Figure 18-24 shows two data annotation hierarchies. The left side shows annotations in MVC 1.0, and the right side shows them in MVC 2.

![](bbox=[0.106, 0.3, 0.696, 0.73])

FIGURE 18-24: Data annotations in MVC and MVC 2

Let's take a look at the most important attributes decorating a model.

# DisplayColumnAttribute

This attribute can be used on properties represented by .NET classes or child models. (You could even call them compound properties.) When MVC renders a property with this attribute, it will display the given property values of the class behind the property. Let's take a look at an example in the form of a partial model code snippet: