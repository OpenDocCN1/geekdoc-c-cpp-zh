```
case dt: DrawTransform => dt
case _ => d.getParent
}
val options = Array[(String, () => Drawable)](
("Ellipse", () => new DrawEllipse(parent)),
("Rectangle", () => new DrawRectangle(parent)),
("Transform", () => new DrawTransform(parent))
).toMap
val choice = Dialog.showInput(propPanel,
"What do you want to add?", "Draw Type",
Dialog.Message.Question,
null, options.keys.toSeq, options.keys.head)
choice match {
case Some(ch) =>
val newChild = options(ch)()
parent.addChild(newChild)
parent.repaint
tree.getModel match {
case m: javax.swing.tree.DefaultTreeModel => m.reload
case _ =>
}
case _ =>
}
}
```

The options array here is an `Array[(String, () => Drawable)]`. You might be tempted to use just an `Array[String, Drawable]` to get this. The problem with that approach is that any time an object is added, the code will create a new instance of every type of `Drawable` in the array. That is extremely wasteful since we only need one and some of the subtypes of `Drawable` that we create later might be fairly large objects with significant overhead in their creation.

Using `() => Drawable` instead of just `Drawable` means that we do not actually create any of the objects unless we invoke the method. In this case, the code `options(ch)()` does that for us on the one function associated with the choice that was selected.

Of course, the real benefit of this approach is that the names and the code to create them are grouped together in such a way that they can be easily reordered or added to with very little chance of the programmer messing things up. Having the string and the type appear on the same line means that they can be moved around and a simple visual inspection can tell you whether or not they have been set up correctly.

# Visibility Options

As was mentioned in the section above, you can put bounds on the visibility restrictions implied by `private` and `protected` using square brackets. Inside the square brackets you can put the name of a bounding scope that you want to have public access to that member. This can be the name of a `package`, `class`, or `trait` that the code is inside of. This allows you to make something visible to the closely related code in a package without opening it up to the whole world.

You can also specify the visibility of `private[this]`, which implies that the member can only be seen by the object it is in. This is more restrictive than plain `private` which will allow it to be seen by all instances of that `class` or `trait`.