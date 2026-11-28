For some things, a picture or illustration is a better way to show intent, so don’t be afraid to sketch something out to support your short sentences. Quality doesn’t matter in this situation; you do not need to be an artist.

You can also augment these short sentences with specific, concrete examples. Examples help you discover details that might have otherwise been missed and help ensure everyone understands things the same way. “An asteroid is at the coordinates (2, 4) with a velocity of (-1, 0). After 1 second passes, its coordinates should be (1, 4)” Even this single example shows that positions and velocities are measured in two directions (side-to-side and top-to-bottom) and that velocities are measured in units per second.

You do not need to collect every single requirement before moving forward. Software is best built a little at a time because your plans for the software evolve as they come together. You can sometimes benefit by having a long-term view of what might be needed later, but those long-term plans nearly always change. (There are situations where change is rare and knowing more details ahead of time is more beneficial. But these are rare.)

# DESIGNING THE SOFTWARE

Once we have identified the next thing to build through writing, supported with pictures and examples, we are ready to begin design. There are many ways to approach design. We will touch on a few, though programmers use a wide variety of techniques. Find a system that works well for you.

# Noun Extraction

A possible first step is to identify the concepts and jobs that the requirements reveal. Concepts that appear in the requirements will often lead to classes of objects in your design. Jobs or tasks that appear in the requirements will often lead to responsibilities that your software must be able to do. Some object in your design must eventually handle that responsibility.

You can start this process by highlighting the nouns (and noun phrases) and verbs (and verb phrases) that appear in the requirements. This is called _noun extraction_ or _noun and verb extraction_. It can be a good first step, but it is not magic. Not all nouns deserve to be classes in our program and not every important concept is explicitly stated in our requirements. It usually involves more work to discover which concepts and tasks are involved. But if you miss something, you can always change it later.

Let’s look closely at this requirement: _Asteroids drift through space at some specific velocity._ The nouns _asteroid_, _space_, and _velocity_ are all potential concepts that we may or may not make classes around, and the verb _drift_ is a job that some object (or several objects) in our system will need to do. We may have some thoughts on how we could start designing our program from this.

While we may use noun extraction (or the other tools described here) to come up with the beginnings of a potential design—a guess about the design—you are not done designing until you have code that solves the problem and whose structure is something you can live with. In that sense, the code itself is the only accurate representation of your design. But most programmers will begin exploring design options in lighter weight and more flexible tools than actual code, such as a whiteboard or pen and paper. With a whiteboard or pen and paper, change is trivial.