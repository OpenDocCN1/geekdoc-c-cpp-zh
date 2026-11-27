# Table A-1 Primitive methods (continued)

| Method Name | Description |
| --- | --- |
| move to | This method causes the object to move to another object. When the method completes, both objects' center points will be in the same location. |
| move toward | This method causes the object to move in the direction of another object. You specify the distance to move in meters. |
| move away from | This method causes the object to move away from another object. You specify the distance to move in meters. |
| orient to | This method orients the object in the same direction as another specified object. When this method executes the object will turn so its up, right, and forward axes are aligned with the axes of the specified object. |
| turn to face | This method causes the object to turn so it is facing another object. |
| point at | This method is similar to the turn to face method, except the object will be tilted so its forward axis is "aiming" at the specified object's center point. |
| set point of view to | This method sets the object's point of view to that of another object. It is commonly used with the camera to move it to the location of another object, and give a view from that object's point of view. |
| set pose | Alice allows you to position an object and its subparts in a certain way and then capture that as a pose. This method causes the object to assume a pose that was previously captured. |
| stand up | This method makes the object "stand up" by aligning the object's up axis with the world's up axis. |
| set color to | This method sets the object's color property to a specified color, making the object appear in that color. |
| set opacity to | This method sets the object's opacity property, which determines the object's transparency. You set this property to some value between 0 percent and 100 percent, where 0 is completely invisible and 100 is completely opaque. |
| set vehicle to | This method sets the object's vehicle property. The vehicle property couples the object with another object. When the other object moves, this object moves with it. |
| set skin texture to | This method sets the object's skin texture property. The skin texture property specifies a graphic image to be displayed on the object. |
| set fillingStyle to | The fillingStyle property determines how the object is displayed. It has three settings: solid, wireframe, and points. The default setting is solid, which causes the object to be displayed as a solid. When the fillingStyle property is set to wireframe, the object is displayed as a wire skeleton that you can see through. When the fillingStyle property is set to points, the object is displayed as a set of points. |