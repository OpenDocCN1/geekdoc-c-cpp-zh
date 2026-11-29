![](bbox=[0.3, 0.1, 0.75, 0.24])

Figure 5.7 Petri nets for Enable, Disable, and Activate.

The task s1 in Figure 5.7 cannot fire unless it has been enabled by the enable task. Once s1 is enabled, it reenables itself every time it fires. The disable task is in Petri net conflict with s1 with respect to the enable place. If the disable transition fires, s1 is disabled.

# 5.2.3 Trigger

Definition Trigger: When activity A triggers activity B, B immediately executes.

Task s1 in Figure 5.8 is partially enabled. When the trigger transition fires, the trigger place is marked, then s1 can fire. There is no convention regarding how long a transition "remains" triggered. The two-headed arrow in Figure 5.8 lets the transition s1 continue to fire until the other inputs are no longer available. If the connecting arrow were just the usual one, s1 could fire only once.

# 5.2.4 Suspend, Resume, and Pause

Definition Suspend: When activity A suspends activity B, activity B no longer executes, but intermediate work is saved. Resume: When activity A resumes activity B, activity B (which has been suspended) starts with the partially completed work that was in progress when it was suspended. Pause: A suspend/resume sequence performed by activity A for/on activity B. Presumably there is a time interval in which B does nothing.

![](bbox=[0.3, 0.755, 0.7, 0.885])

Figure 5.8 Petri net for the ESML Trigger.