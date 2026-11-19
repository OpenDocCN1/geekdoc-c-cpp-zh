The requirements team members provide each other with copies of their prepared materials and resume their dialogue.

"OK, we agree on the problem statement."
"Yes."
"What do we do about the multiple languages? Are there separate tools?"
"We want a common output so that only a small amount of new training is necessary for users."
"What about a common input?"
"Yes, as much as possible. Let's keep a GUI out of it until the last possible moment. Perhaps we should delay GUI introduction to the second generation of the tool."
"I don't agree. But let's keep the user interface simple."
"Let's do a demo of the simplest prototype."
"We'll handle one source code input file at a time."
"What about multiple languages used for source? That's the way we develop source code now, multiple languages for software systems. We use Motif and Builder Xcessory for UNIX software development, spreadsheet software for PC applications, and SQL or MySQL everywhere. Many of our systems get ported to other environments as part of the company's reuse program. We often have to interface software components written in different languages."

"Let's simplify. We'll only consider software subsystems written in a single language."

"Huh?"

"OK, that was vague. Just restrict the requirements to have only one source code language treated at a time. That is, the system must be invoked one time to handle C source code files, a second time for C++, and a third time for Java."

"Do we prompt the user or allow the type of input files to be specified as a command-line argument?"

"Having command-line arguments usually force coding in C or C++. Do we want to make this decision yet?"

"Probably not. Let's defer action on this item until the customer decides."

"OK."

"What about displaying the call graph?"

"That's a more fundamental problem. If we only analyze portions of a program at a time, say the portion written in C, then how do we treat calls to functions not included in the source code files we analyze?"

"It's the same problem if the entire program being analyzed was written in C, but we only analyzed some of the source files in the program at a time. We would simply flag any functions that were called, but for which the source code was not provided to be analyzed."

"I see. It's the same way we would treat any library functions."

"Do we want to use the IDE of our CASE tool to do the graphs?"

"Maybe. We already have that capability. Still, it might be better to find something open source that does that. I hear we might be changing our CASE tool anyway, to save some costs."

"Right. Anything else?"