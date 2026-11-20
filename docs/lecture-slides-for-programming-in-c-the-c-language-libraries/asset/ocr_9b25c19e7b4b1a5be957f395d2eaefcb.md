+   - command line interface has following form:
+     `gprof [options] [executable_file] [profile_file...]`
+   - `executable_file` defaults to `a.out`
+   - `profile_file` defaults to `gmon.out`
+   - some common options include:

| Option | Description |
|---|---|
| -b | omit explanations of meaning of all fields in output |
| -I dirs | add directories dirs to search path for source files |
| -p | show flat profile |
| -q | show call graph |
| -h | print help information and exit |
| -s | summarize information in profile data files and write to gmon.sum |