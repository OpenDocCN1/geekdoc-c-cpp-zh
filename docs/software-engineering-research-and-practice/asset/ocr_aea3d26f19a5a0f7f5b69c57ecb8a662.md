In our verification model, the parallel processes in a state machine are combined into one sequential process in Promela. Although, our verification model cannot represent all the behaviors of the diagram with parallel processes, it is useful in the early verification stage because a simple model prevents state explosion and reduces the cost of verification.

# 3.1 Overview

The inputs to our translation method are the state machine diagram and information about its variables. Information about the serialized state machine is stored in an XML [5] file, and information about its variables is stored in a CSV file. The translation rules shown below translate the components of the diagram into their corresponding description in Promela.

+   1) The state names in the diagram are translated into mtype values in Promela.
+   2) An mtype variable that represents the current state is provided for each region in the diagram.
+   3) The event names in the diagram are translated into mtype values.
+   4) An mtype variable that represents the current event occurrence is provided.
+   5) On the basis of the input variable information, the corresponding variables in Promela are provided for the variables in the statement or guard condition in the diagram.
+   6) The initial pseudo state is translated into an inline macro description.
+   7) The states, including composite states, are translated into three types of inline macros.
+   8) The outgoing transitions of a state are translated into one inline macro.
+   9) The regions are translated into two types of inline macros.
+   10) The final state in each region is translated into an inline macro.
+   11) The event occurrence model is described as an inline macro.
+   12) The behavior of the original state machine is described by one process in Promela.

In the following subsections, we explain our translation rules in detail along with translation examples. Each of the following examples are obtained by translating the corresponding element of the state machine diagram shown in Fig. 1.

# 3.2 Declaration of Values and Variables

Each state name and event name is translated into an mtype value in Promela (lines 1–4, 10). Each variable representing the current state in a region is declared an mtype variable (lines 6–9), and each variable representing current event occurrence is declared an mtype variable (line 11). Each variable in guard conditions and actions in the state

![](bbox=[0.51, 0.1, 0.9, 0.24])

Fig. 1: State Machine Diagram for a Simple Air Conditioner

machine diagram is translated into a variable in Promela using the variables information in the CSV file(lines 13–17).

```
mtype = (top_init, top_stop, top_doing,
    top_final);
mtype = (doing_heat_init, doing_heat,
    doing_wait);
mtype = (doing_humidification_init,
    doing_humidification, doing_humidifyoff);
mtype = top_state = top_init;
mtype doing_heatState = doing_heat_init;
mtype doing_humidificationState = doing_humidification_init;
mtype = (NULL, finish, poweron, poweroff,
    when01, when02, humidifyon,
    humidifyoff);
mtype event = NULL;
int nowtemp = 25;
int maxtemp = 30;
int mintemp = 20;
bool heater = false;
bool tempmonitor = false;
```

# 3.3 Translation of Initial Pseudo States

Initial pseudo states are translated into inline macros that each has an inline macro call for the state entry behavior. The state is pointed to by the initial pseudo state.

```
inline T_init() {
    S_stop_entry()
}
```

# 3.4 Translation of States

Each state is divided and translated into three inline macros: entry part (lines 1–6), do part (lines 8–11), exit part (lines 13–19). The entry part represents the entry behavior of the state, the do part represents the do behavior, and the exit part represents the exit behavior. In addition, when the state has regions, the exit part has inline macro calls for the entry behaviors into the regions (lines 4–5), the do part