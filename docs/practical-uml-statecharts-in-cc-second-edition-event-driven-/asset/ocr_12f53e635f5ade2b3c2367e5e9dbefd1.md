# Table 3.1: Two-dimensional state table for the time bomb

| | UP | DOWN | ARM | TICK |
|---|---|---|---|---|
| Setting | setting_UP(), setting() | setting_DOWN(), setting | setting_ARM(), timing | empty(), setting |
| Timing | timing_UP(), timing | timing_DOWN(), timing | timing_ARM(), setting(*) | timing_TICK(), timing(**) |

Notes:
(*) The transition to "setting" is taken only when (me->code == me->defuse).
(**) The self-transition to "timing" is taken only when (e->fine_time == 0) and (me->timeout != 0).

# 3.4.1 Generic State-Table Event Processor

One of the most interesting aspects of the state-table approach is that it represents a state machine as a very regular data structure (the table). This allows writing a simple and generic piece of software called an event processor that can execute any state machine specified in the tabular form.

As shown in Figure 3.5, the generic event processor consists of the StateTable structure that manages an external array of transitions and the Event structure for

![](bbox=[0.12, 0.53, 0.9, 0.88])

# Figure 3.5: The structure of a generic state table-based event processor.