![](bbox=[0.35, 0.06, 0.7, 0.42])

# Figure 14.7 PIN Try finite state machine.

# Table 14.2 Port Events in the PIN Try Finite State Machine

| Port Input Events | Port Output Events |
|---|---|
| Digit | echo 'X- . -' |
| Cancel | echo "XX- ." |
| | echo "XXX-" |
| | echo "XXXX'" |

performed by the test executor (person or program). Tables 14,3 and 14.4 follow two paths through the hierarchic state machines. Table 14.3 corresponds to a thread in which a PIN is correctly entered on the first try. Table 14.4 corresponds to a thread in which a PIN is incorrectly entered on the first try, cancels after the third digit on the second try, and gets it right on the third try. To make the test case explicit, we assume a precondition that the expected PIN is 1234.

The event in parentheses in the last row of Table 14.3 is the logical event that “bumps up” to the parent state machine and causes a transition there to the Await Transaction Choice state.

If you look closely at Tables 14.3 and 14.4, you will see that the bottom third of Table 14.4 is exactly Table 14.3; thus, a thread can be a subset of another thread.

# 14.4 Structural Strategies for Thread Testing

Although generating thread test cases is easy, deciding which ones to actually use is more complex. (If you have an automatic test executor, this is not a