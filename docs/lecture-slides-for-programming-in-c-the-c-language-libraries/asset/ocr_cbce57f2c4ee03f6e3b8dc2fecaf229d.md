+   - To set the variable `$name` to the value `$value`, use a command of the form:
+   
+     `git config [options] $name $value`

+   - To unset the variable `$name`, use a command of the form:
+   
+     `git config [options] --unset $name`

+   - To list all of the current variables settings, use a command of the form:
+   
+     `git config [options] -l`

+   - Some commonly-used options include:

| Option | Description |
|---|---|
| --system | consider only the system-wide settings |
| --global | consider only the global (i.e., per-user) settings |
| --local | consider only the local (i.e., per-repository) settings |