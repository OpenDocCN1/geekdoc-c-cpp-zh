![](bbox=[0.14, 0.13, 0.86, 0.51])

# Application with Data

It repeats, but something is wrong here - every name says “Felipe”! We need a way to pass data into the child component.

Thankfully, Angular provides a way to do this: the @Input decorator.

# Accepting Inputs

Remember that in our UserItemComponent we had set this.name = 'Felipe'; in the constructor of that component. Now we need to change this component to accept a value for this property.

Here's what we need to change on our UserItemComponent: