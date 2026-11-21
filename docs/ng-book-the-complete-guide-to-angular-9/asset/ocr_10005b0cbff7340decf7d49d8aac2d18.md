There are a few things that need to be taken into consideration when designing your mobile application. You need to worry about the screen layout and the screen components.

# Planning the NativeScript Page Layout

When designing a web application, common layout components include `<div>` tags and `<table>` tags. Generally if you want a grid of rows and columns you'd use a table and if you wanted a stack of components you'd use a div because it acted as a container.

In NativeScript, you don't have the `<div>` and `<table>` tags, but you have something similar. Instead you have the `<StackLayout>` and `<GridLayout>` tags.

So let's compare web and NativeScript.

Let's say we wanted to contain a bunch of HTML components on a website. You might do something like the following:

```
```
<div>
    <span>Nic Raboy was here</span>
    <span>https://www.thepolyglotdeveloper.com</span>
</div>
```
```

To accomplish the same in a NativeScript application, you'd do the following:

```
```
<StackLayout>
    <Label text="Nic Raboy was here"></Label>
    <Label text="https://www.thepolyglotdeveloper.com"></Label>
</StackLayout>
```
```

In both the web and NativeScript scenarios you can nest the `<div>` and `<StackLayout>` tags as appropriate to create more component groupings.

The use of grids in NativeScript and on the web are a bit different in structure, but the same in concept. Take the following HTML: