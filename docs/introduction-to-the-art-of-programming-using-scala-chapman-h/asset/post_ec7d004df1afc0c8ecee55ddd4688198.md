
Each actor can be working on its own, independent of the others, and doing a specialized task that perhaps only it does.

The actions of an actor are motivated by messages received from other actors. In the assembly-line analogy, a message could be an object that moves from one station to a bin by the next one or perhaps a shout giving people information. Either way, the message simply passes information from one actor to another. If that interaction comes in the form of a physical object, the actor that does the passing stops interacting with the physical object after passing it on.

The way the actor model works in threads and how it prevents standard problems like race conditions is dependent on the condition that when something is passed in a message, the sender stops changing it. You can picture each actor as having its own thread.1 Each actor can also have mutable data that it keeps privately. This is where the actor model differs from a pure functional approach. Mutability is allowed, but it needs to be internal to one actor at a time. Actors receive messages to act on instead of having methods called on them. The difference is subtle, but significant. A method call passes control of a thread from one object to another. A message that is sent from one actor to another does not give the receiving actor control over the thread of the sender. It is just information that is being sent, not thread control. This prevents race conditions and deadlocks because mutable data is localized to a single actor/thread.

1 As we will see later in the chapter, you often do not want this extreme view to be the reality as there could be millions of actors and you do not really want to have millions of threads. Still, as the programmer will not be controlling the threads manually, the only safe assumption is that each actor could be acting on a separate thread.

A big part of the advantage of using actors, and why they are generally easier and less error prone than using thread level controls, is that you can think about your problem at a higher level. Instead of thinking about threads and synchronization, you approach the problem as having different actors that each work mostly independently and communicate with one another. Each actor can have a state and mutate that state. They each behave differently depending on the state that they are in. Indeed, you probably should not spend much time thinking about the fact that actors can be performing actions in parallel when you are working on an actor-based program. That part will simply fall out and multiple threads will automatically be used when it fits.

The actor model of parallelism is not unique to Scala. The Erlang programming language is probably the one most commonly associated with actors. Erlang is a functional language that does pretty much everything through actors. The Scala libraries even borrow from Erlang syntax so that sending messages to actors in Scala looks the same as it would in Erlang.

## 34.2 scala.actors Package

The standard actor implementation for Scala is found in the scala.actors package. This package was briefly mentioned in chapter 21 as a simple way to spawn threads with or without getting a return value using Futures, future or Actor.actor respectively. While the use of Actor.actor technically makes an actor, it has very limited functionality because the body is not in the scope of a new class that is a subtype of the Actor class. To make fully functional actors we need to create a new class that extends Actor.

The Actor type has one abstract method in it that must be implemented by all concrete subtypes, act() :Unit. As the name implies, this method defines what the actor will do when it starts running. This is demonstrated in the following REPL sequence.

```
scala> import actors._
import actors._
```

```
scala> val actor = new Actor {
|   def act {
|     println("Hello world!")
|   }
}
```

```
actor: java.lang.Object with scala.actors.Actor = $anon$103686e091
```

```
scala> actor.start
res0: scala.actors.Actor = $anon$103686e091
scala> Hello world!
```

Note that the print statement is not actually executed until the actor is told to start. When it is told to start, the line is printed using a separate thread from the REPL. In this case, that caused it to be printed after a prompt. What was done here is basically a longer version of this.

```
scala> Actor.actor { println("Hello world!") }
Hello world!
res1: scala.actors.Actor = scala.actors.Actor$$anon$1@7c7bdb49
```

When you call Actor.actor, the argument becomes the body of a new subtype of Actor and the start method is called on an instance of that type.

You can only call the start method once. Further calls to that method will not cause anything to happen. To make the act method occur again, the restart method can be called.

### 34.2.1 The receive Method and Messages

Used in the way shown above, an actor is little more than a separate thread for some action to take place in. To make more of the actor model we need to pass messages between actors and have the actors react to those messages. Messages are sent using an exclamation point using the form actor ! message. The message has type Any so you can send anything that you wish as a message. There are some things, like case classes that work better for reasons that we will discuss here.

One way to have an actor get a message is by having it call receive. The receive method takes a single argument of a partial function. That partial function should have cases for the messages that the actor should handle with that receive. The fact that receive takes a partial function with cases is one of the first reasons why case classes make sense as messages. Anything that you can do pattern matching on makes sense when you are writing a partial function. This includes literals for numbers, strings, and tuples. The problem with using such built-in types is that the type itself does not carry meaning and this can lead to problems as an application grows. Using meaningful types can be just as important as using meaningful names for variables, methods, or types themselves.

Simple examples of actors are a bit lacking in their illustrative power. They are somewhat like little examples of object-orientation. They do not sufficiently motivate the topic. For that reason, we will instead look at pieces of code that are related to the larger example with

![](img/ac77fa5629f6b6775571d77945ea990e_860_0.png)

### FIGURE 34.1: These are the standard graphical representations of “and”, “or”, and “not” gates.

project integration that will be fully fleshed out in section 34.3. The example code we will develop in that section uses actors to model elements in circuits at the level of logic gates. This will be put in the drawing program and use the Clickable trait like the DrawGraph did so that the user can build circuits graphically.

Computer circuits are built using the basic component of a transistor. Transistors can be connected in ways that produce the behavior of the logic operations that we have been using in logic operations since chapter 4: and, or, and not. These are commonly represented in graphical diagrams using the shapes shown in figure 34.1. The solid lines coming in and out of the gates represent wires that can be at a voltage that represents 0 or 1.

The simulation will use actors for the gates and wires. A basic implementation of a Wire class along with case classes for the types of messages that would be sent to the wires is shown below. The wire has a Boolean state for the voltage that is on it, values for the Cartesian position it should be drawn at, and a Buffer of the gates that it connects to.

```
private class Wire(private[this] var state:Boolean,
                   private[this] var x:Double,
                   private[this] var y:Double) extends Actor{
  private[this] val outs = mutable.Buffer[Gate]()
  def act {
    while(true) {
      receive {
        case SetWire(v) =>
          if(v!=state) {
            state = v
            outs foreach ( _ ! WireChange(state,this))
            drawing.refresh
          }
        case MoveTo(nx,ny) =>
          x = nx
          y = ny
        case GetPos => sender ! (x,y)
        case GetPosAndState => sender ! PositionAndState(x,y,state)
        case ConnectWireOutput(g) =>
          outs += g
          g ! WireChange(state,this)
        case DisconnectOut(g) => outs -= g
      }
    }
  }
}
private case class SetWire(value:Boolean)
private case class MoveTo(x:Double,y:Double)
```
