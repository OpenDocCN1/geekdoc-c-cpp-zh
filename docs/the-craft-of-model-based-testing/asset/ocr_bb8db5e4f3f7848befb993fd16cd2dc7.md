```
/** System.cqa: Declaration of the external interface of the system being modeled.
*/
system
{
 Inbound in : ControlSignal, EndOfDown, EndOfUp, LaserBeam;
 Outbound out : MotorStart, MotorStop, MotorReverse;
}

record ControlSignal [ ]
record EndOfDown [ ]
record EndOfUp [ ]
record LaserBeam [ ]
record MotorStart [ String direction; ]
record MotorStop [ ]
record MotorReverse [ ]
```

```
/** GarageDoorController.cqa: Declaration of 'GarageDoorController' state
machine instance. */
class GarageDoorController extends StateMachine
{
 /** The default constructor. */
 public GarageDoorController() [ ]

 public void startMotor( String direction ) {
 MotorStart start;
 start.direction = direction;
 out.send( start );
 }

 public void stopMotor() {
 MotorStop stop;
 out.send( stop );
 }

 public void reverseMotor() {
 MotorReverse reverse;
 out.send( reverse );
 }
}
```

The state sequences in these 17 test cases use the following abbreviations (from Chapter 13): s1: Door Up, s2: Door Down, s3: Door stopped going down, s4: Door stopped going up, s5: Door closing, and s6: Door opening.