# Chimera — MatchTool 2

Application domain: Graphical editing and interface editing

Intended users: End users

# Uses and Users

# How does the user create, execute and modify programs?

# User Interaction

MatchTool 2 automates repetitive search and replace tasks. The user draws (or copies) in the search pane an example of a valid match, and then draws (or copies) in the replace pane an example exhibiting the desired changes. By setting checkboxes, the user specifies which properties of the search and replace pane objects are significant. Additional parameters, such as scale and rotation invariance, can be set to further control the search and replace process.

The user can specify relevant geometric features and tolerances in the search and replace patterns by editing constraints (in the Chimera editor, objects can be described in terms of constraints).

The user can create multiple rules and make any subset of them active at a given time. An active rule fires automatically whenever an instance of its search pattern occurs.

# Feedback about capabilities and inferences:

Search and replace patterns are defined and displayed graphically in MatchTool 2. The search and replace panes are instances of the Chimera editor, and can use its built-in constraint facility to present an iconic view of the constraints.

# Inference

Inferencing: None. The user edits data descriptions, pictures and constraints.

Program constructs: Repeated search and replace rules.

# Knowledge

# Types and sources of information:

The types of constraints include distance, slope, angle, and others.

# Machine, language, size, date:

# Implementation

Chimera runs on Sun Sparcstations, under the PostScript-based OpenWindows system. The code is a mix of Common Lisp, C, and PostScript. MatchTool 2 is 3K lines of commented Common Lisp (excluding the constraint solver). The initial graphical search tool was built in 1987. Constraints were added in 1991.

# Notable Features

MatchTool 2 can be used to make repetitive changes to graphical properties, shapes, and geometric relationships. It can be used to create shapes defined by graphical grammars, and perform end-user-defined scene beautifications.