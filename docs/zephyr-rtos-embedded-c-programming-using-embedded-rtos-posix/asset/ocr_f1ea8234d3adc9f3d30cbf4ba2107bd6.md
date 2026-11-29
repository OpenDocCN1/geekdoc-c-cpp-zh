The build system looks for bindings in dts/bindings subdirectories in the Zephyr repository, the application source directory, the board directory of the application as well as directories specified in the DTS_ROOT CMake variable, and also in any module that defines a dts_root in its Build settings. When matching nodes to bindings, the build system will consider any YAML file in any of these locations, including their subdirectories.

# The Syntax of Binding Files

The aim of this section is to provide a practical introduction to the syntax of binding files that will be sufficient to make sense of binding files that you will come across in Zephyr example projects and in actual Zephyr applications encountered in development work. The top-level value in a binding file is a YAML mapping, which is a collection of key:value pairs. The contents of such a file can be illustrated by a didactic example file like the one shown here, which consists of comments and associated key:value combinations.

```
# A high level description of the device the binding
applies to:
description: |
    This is the Vendomatic company's foo-device.

    Descriptions which span multiple lines
    (like this) are OK,
    and are encouraged for complex bindings.

See https://yaml-multiline.info/ for formatting help.
# You can include definitions from other bindings using
this syntax:
include: other.yaml
```