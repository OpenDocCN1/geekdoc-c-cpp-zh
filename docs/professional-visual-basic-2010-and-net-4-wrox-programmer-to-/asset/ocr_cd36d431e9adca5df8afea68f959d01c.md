Several composite activities may cooperate to complete a single logical action by grouping other activities:

| ACTIVITY | DESCRIPTION |
| :--- | :--- |
| CompensatableSequence | Similar to the Sequence activity (see below). This activity differs in that it supports 'undoing' the child activities. You can think of this in terms of a transaction: if one child activity fails, then the completed activities must be rolled back. The CompensatableSequence activity includes handles that enable the developer to perform this correction. |
| ConditionedActivityGroup | Includes a number of child activities that are run based on a condition. All child activities will execute until some defined condition occurs. This provides a means of grouping a number of related activities into a single activity. |
| EventDriven | Responds to an external event to initiate a set of activities. This is similar to the HandleExternalEvent activity, but the events are internal to the workflow. This activity is commonly used in a state machine workflow to move between the states. |
| FaultHandler | Enables handling an error within a workflow. You use the FaultHandler activity to either correct or report the error gracefully. For example, a timeout may occur, triggering a fault condition in the workflow. This handler could contain other activities that are responsible for an alternate method of processing the item. |
| Parallel | Contains a series of child activities that run concurrently. You should only use this if either the child activities do not affect the data or the order of change is not important. |
| Sequence | Contains a series of child activities that run in order. This is the default model for a workflow. Each child activity must complete before the next one begins. |

State activities represent the current state of the data and process for the workflow. They are only used within state machine workflows:

| ACTIVITY | DESCRIPTION |
| :--- | :--- |
| State | Represents the current state of the workflow. For example, in a workflow driving a voice-mail system, the state would represent the current menu item selected by a client. |
| StateFinalization | Provides an activity to handle the actions needed as a given state is completed. This would provide a place to record the user's selection or to free up resources used by the state. |
| StateInitialization | Provides an activity to handle the actions needed before the given state is entered. This would enable the creation of any data or code needed to prepare for the state functioning. |

The final group of activities are those that perform some action. You already saw this activity type in the form of the codeActivity. These activities are the cornerstone of any workflow. The standard activities in this group include the following:

| ACTIVITY | DESCRIPTION |
| :--- | :--- |
| Code | Enables custom Visual Basic Code to be performed at a stage in the workflow. You can use these whenever you need to perform some action not done by another activity. Whenever you use one of these — especially if you use the same type of code frequently — you should consider moving the code into a custom activity. |
| Compensate | Enables custom code to undo a previous action. This is typically done if an error occurs within the workflow. |