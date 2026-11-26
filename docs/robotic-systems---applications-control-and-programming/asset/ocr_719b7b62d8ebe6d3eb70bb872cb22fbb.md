is used to specify the unit in which time values are annotated. In the UML Profile for the CORBA-based PSM, an abstract task is specified (cannot be instantiated) and the two variants (1) standard task and (2) realtime task are derived from it. They are both not abstract and can thus be instantiated by the component builder to create the model. The standard task adds an optional attribute referencing to a SMARTTIMER meta-element. This is used to emulate periodic non-realtime tasks which are not natively supported by standard tasks of the CORBA-based SMARTSOFT implementation.

# 4.3.2 Model transformation and code generation steps

The M2M transformation maps the platform independent elements of the PIM onto platform specific elements of the selected target platform. Such a mapping is illustrated by the example of the SmartTask (fig. 15 left) and the CORBA-based PSM. The SmartTask comprises several elements which are necessary to describe a task behavior and its characteristics.

![](bbox=[0.112, 0.325, 0.888, 0.53])

Fig. 15 Model transformation and code generation steps illustrated by the example of the SMARTTASK. Left: Transformation of the PIM into a PSM. Right: Code generation and Generation Gap Pattern.

```
class task_attr {
create this_attribute/taskattr/smarttask_attr_component_cap :
cap_package_attribute_definition {
cap_package_attribute_definition {
if (tk_isRealtime == true) {
set_periodattribute(this, "taskattr::period", "period", "tk_period");
set_starttimeattribute(this, "taskattr::starttime", "starttime", "tk_starttime");
set_endtimeattribute(this, "taskattr::endtime", "endtime", "tk_endtime");
set_deadlineattribute(this, "taskattr::deadline", "deadline", "tk_deadline");
set_priorityattribute(this, "taskattr::priority", "priority", "tk_priority");
set_repetitionattribute(this, "taskattr::repetition", "repetition", "tk_repetition");
} else {
this.applyStereotype("taskattr::SmartTaskAttr");
set_periodattribute(this, "taskattr::period", "period", "tk_period");
set_starttimeattribute(this, "taskattr::starttime", "starttime", "tk_starttime");
set_endtimeattribute(this, "taskattr::endtime", "endtime", "tk_endtime");
set_deadlineattribute(this, "taskattr::deadline", "deadline", "tk_deadline");
set_priorityattribute(this, "taskattr::priority", "priority", "tk_priority");
set_repetitionattribute(this, "taskattr::repetition", "repetition", "tk_repetition");
}
set_nameattribute(this, "taskattr::SmartTaskAttr", "name", "cap_addAttribute(task_name, tk_period, tk_isRealtime_name)")
}
}
```

Fig. 16 PIM to PSM model transformation of the SMARTTASK depending on the attribute isRealtime.