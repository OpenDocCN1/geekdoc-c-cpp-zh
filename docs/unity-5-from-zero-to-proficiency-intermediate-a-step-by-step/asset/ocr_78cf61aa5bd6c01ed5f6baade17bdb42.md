# CONTROLLING AN ANIMATOR CONTROLLER FROM A C# SCRIPT

So at this stage, you might be comfortable with the idea of states, transitions, and Animator Controller; what we will do here is to control the Animator Controller, that we have created earlier, from this script; so we will be able to:

+   - Access this Animator Controller.
+   - Check what state we are in (i.e., the active state).
+   - Perform actions depending on the active state.
+   - Set values for parameters so that transitions can occur between states.

So let's get started:

+   - Create a new C# script called ControlNPCFSM.
+   - Drag and drop this script on the object testFSM.
+   - Once this is done, we can open our script and start editing it, bearing in mind that, because it is attached to the object testFSM, we will be able to access its components directly, including the Animator Controller.
+   - Please modify the code as follows (new code in bold).