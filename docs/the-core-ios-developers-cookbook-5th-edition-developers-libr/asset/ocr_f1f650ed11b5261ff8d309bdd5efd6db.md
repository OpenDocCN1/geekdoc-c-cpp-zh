| Type | Format | Example |
| :--- | :--- | :--- |
| Supervision | | H: [view1] | Make View 1's width size to that of the superview. |
| Relations | == <= >= | H: [view1]-(>=20)-[view2] | Set View 2's leading edge at least 20 points from View 1's trailing edge. |
| Metrics | metric | H: [view1(==someWidth)] V: [view1]-mySpacing-[view2] | Metrics are keys. someWidth and mySpacing must map to NSNumber values in the passed metrics dictionary. |
| Flush alignment | [item][item] | H: [view1][view2] | Sets View 1's trailing edge flush with View 2's leading edge. |
| Flexible space | [item]->(>=0)-[item] | [view1]->(>=0)-[view2] | Views can stretch apart as needed, "at least zero points apart." |
| Fixed space | [item]-[item] | [view1]-[view2] | Leave a small system-defined fixed space (8 points) between the two views. |
| Custom Fixed space | [item]-gap-[item] | V: [view1]-20-[view2] | Set View 1's bottom 20 points from view 2's top. |
| Fixed width or height | [item(size)] [item(==size)] | [view(50)] | Set View 1's extent to exactly 50 points along this axis. |
| Minimum and maximum width/height | [item(>=size)] [item(<=size)] | [view(>=50)] [view(<=50)] | Limit View 1's minimum or maximum size for this axis. |
| Match width/height with another view | [item(==item)] [item(<=item)] [item(>=item)] | [view1(==view2)] | Matches View 1 to View 2's size along the axis. |
| Flush with supervision | [item] [item] | V: [view1] [item] | Set View 1's top flush with the superview's top. |