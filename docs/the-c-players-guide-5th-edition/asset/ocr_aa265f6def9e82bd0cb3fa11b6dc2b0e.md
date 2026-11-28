accessibility levels instead of leaving it to coincidence. If you decide you prefer using the default in a few months, you can quit writing it out explicitly.

By the way, while type definitions must be either `public` or `internal`, members of a class can be `public`, `private`, or `internal`. (For an enumeration, members are automatically public, and you cannot change that.)

The compiler ensures that you cohesively use accessibility levels and flags inconsistencies as compiler errors. For example, if you have a `public` class with a `public` method whose return type is an `internal` class, the compiler will report it as an error. This method would inadvertently publicly leak something you indicated should be `internal`.

| Challenge | Vin's Trouble | 50 XP |
|---|---|---|

“Master Programmer!” Vin Fletcher shouts at you as he races to catch up to you. “I have a problem. I created an arrow for a young man who took it and changed its length to be half as long as I had designed. It no longer fit in his bow correctly and misfired. It sliced his hand pretty bad. He’ll survive, but is there any way we can make sure somebody doesn’t change an arrow’s length when they walk away from my shop? I don’t want to be the cause of such self-inflicted pain.” With your knowledge of information hiding, you know you can help.

# Objectives:

+   - Modify your Arrow class to have `private` instead of `public` fields.
+   - Add in getter methods for each of the fields that you have.