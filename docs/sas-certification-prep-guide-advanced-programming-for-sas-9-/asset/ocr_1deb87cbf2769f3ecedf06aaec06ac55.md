+   - Points to Remember .................................... 462
+   - Quiz .................................................... 462

# ## Overview

# ### Introduction

One of the most useful aspects of macro programming is the ability to reuse your macro programs. In “Creating and Using Macro Programs” on page 390, you learned that compiled macros are stored in a temporary SAS catalog by default and are available for execution anytime during the current SAS session. You also learned that macros stored in this temporary SAS catalog are deleted at the end of the SAS session.

You might want to store your macros permanently so that you can reuse them in later SAS sessions or share them with others. There are several ways of storing your macro programs permanently and of making them accessible during a SAS session. The methods that you will learn in this chapter are

+   - the %INCLUDE statement
+   - the autocall macro facility
+   - permanently stored compiled macros.

# ### Objectives

In this chapter, you learn to

+   - use the %INCLUDE statement to make macros available to a SAS program
+   - use the autocall macro facility to make macros available to a SAS program
+   - use SAS system options with the autocall facility
+   - create and use permanently stored compiled macros.

# ### Prerequisites

Before beginning this chapter, you should complete the following chapters:

+   - “Performing Queries Using PROC SQL” on page 4
+   - “Introducing Macro Variables” on page 304
+   - “Processing Macro Variables at Execution Time” on page 344
+   - “Creating and Using Macro Programs” on page 390.

# ## Understanding Session-Compiled Macros

In “Creating and Using Macro Programs” on page 390, you learned that you can submit a macro definition in order to compile a macro. For example, when you submit the macro definition shown here, the macro processor compiles the macro Prtlast.