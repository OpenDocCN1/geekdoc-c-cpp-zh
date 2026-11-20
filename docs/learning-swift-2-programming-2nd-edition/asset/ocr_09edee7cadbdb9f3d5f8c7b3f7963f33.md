```
class func didCollideWith(contact
contact:SKPhysicsContact,collideA:UInt32, collideB:UInt32) ->Bool {
    let bitMaskA = contact.bodyA.categoryBitMask
    let bitMaskB = contact.bodyB.categoryBitMask
    let b = bitMaskA & collideA != 0
    let c = bitMaskB & collideB != 0
    let a = bitMaskB & collideA != 0
    let d = bitMaskA & collideB != 0
    return (b && c) || (a && d)
}
```

Now we can pass in the contact object and the binary category of the object, and this function will tell you whether one collided with the other, by doing some binary operations on the categoryBitMasks. We would add this method in our didBeginContact method because that method has access to the contact that just happened. We can say something like this:

Click here to view code image

```
func didBeginContact(contact: SKPhysicsContact) {
    if GameHelpers.didCollideWith(contact: contact,
        collideA: GameHelpers.Character.Ghost.rawValue,
        collideB: GameHelpers.Character.Hero.rawValue) {
        print("ghost and hero collided")
    }
}
```

Notice we use the rawValue of the enum in the GameHelper to get the integer back from the enum. Although the method is a large amount of code to write, it is terse in its implementation.

Now we have a tool to see whether two nodes collided. We could use one more helper method to quickly return the node from a contact that has a specific name value. For example, if we know that two nodes collided and we want to grab the one node named hero back from the collision quickly, we can do so with this method. Add this method to your GameHelper class:

Click here to view code image

```
class func getNodewith
(contact contact:SKPhysicsContact, nodeName:String) -> SKNode? {
    if contact.bodyA.node! != nil &&
        contact.bodyA.node!.name != nil &&
        contact.bodyA.node!.name! == nodeName {
        return contact.bodyA.node!
    } else if contact.bodyB.node! != nil &&
        contact.bodyB.node!.name != nil &&
        contact.bodyB.node!.name! == nodeName {
        return contact.bodyB.node!
    } else {
        return nil
    }
}
```

This method is simple in that it just has to check whether the node is in bodyA or bodyB and, if it is, return it. It has to return an optional because we don't know that any node exists with that name in the contact. For example, if the collision was between a hero and ghost and we are looking for a node named diamond, we probably won't find it.