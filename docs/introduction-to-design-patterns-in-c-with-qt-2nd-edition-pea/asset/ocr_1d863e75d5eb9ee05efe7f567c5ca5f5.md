![](bbox=[0.12, 0.12, 0.88, 0.53])

FIGURE 13.13 ModelTest in the Debugger

# EXAMPLE 13.23 src/libs/modeltest/readme.txt

To use the model test do the following:

+   1) Include the pri file at the end of your project pro file using the include() command like so:

```
include(../path/to/dir/modeltest.pri)
```

+   2) Then in your source include "modeltest.h" and instantiate ModelTest with your model so the test can live for the lifetime of your model.

For example: