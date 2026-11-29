# # Chimera — Constraints from multiple snapshots

# Uses and Users

Application domain: Graphical editing and interface editing

Intended users: End users

# User Interaction

How does the user create, execute and modify programs?

The user creates two or more pictures of a scene in different configurations, and takes "snapshots" of them. The system determines which geometric features of the objects remain the same throughout; these are inferred as constraints. When the user moves parts of the scene in the future, these constraints are invoked automatically. To eliminate a constraint, the user simply moves the part that was constrained and takes another snapshot. There is no need to add constraints, since the system remembers the relations that held true in all snapshots.

Feedback about capabilities and inferences:

Inferred constraints can be displayed as icons attached to the affected parts, and their effects tested by manipulating objects with constraints turned on.

# Inference

Inferencing:

The system generalizes by dropping constraints that do not apply to all examples.

Types of examples: Uses multiple examples.

# Knowledge

Types and sources of information:

The snapshot mechanism can infer all of the geometric constraints incorporated in Chimera, a set based on constraints that have proven useful in other editors. The inferences are based purely on the geometry of the scene, and do not depend on domain knowledge describing an illustration's semantics.

# Implementation

Machine, language, size, date:

Chimera runs on Sun Sparcstations, under the PostScript-based OpenWindows window system. The code is a mix of Common Lisp (25K lines), C (3K lines), and PostScript (2K lines). Of this, the code for inferring constraints from multiple snapshots is about 2K lines of Lisp code, and Chimera's other general constraint support is 2K lines of Lisp and 1.5K lines of C (these numbers include comments). 1990.