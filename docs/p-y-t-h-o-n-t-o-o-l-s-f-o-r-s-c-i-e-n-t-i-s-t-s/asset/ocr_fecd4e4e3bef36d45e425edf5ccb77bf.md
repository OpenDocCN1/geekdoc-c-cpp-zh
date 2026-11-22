opposed to having the environment, the data, and things like Jupyter notebooks stored in different, unrelated locations. Third, you can use the same name, such as `conda_env`, for all your environments, making them instantly recognizable to anyone.

Like environments in the default location, your new environment will show up when using the `conda env list` and `conda info -e` commands, though it won't have an official name, such as `my_first_env` or `base` (see the * in Figure 2-17).

![](bbox=[0.225, 0.215, 0.89, 0.36])

Figure 2-17. The output of the `conda info -e` command showing the active environment on the D:\ drive.

Not surprisingly, there are some drawbacks to specifying an install path other than the default location when creating conda environments. For instance, conda won't be able to find your environment with the --name flag. For example, to list the contents of `my_first_env`, located in the default location, you can simply enter the following:

```
conda list -n my_first_env
```

For environments in other locations, you must use the --prefix flag plus the full path:

```
conda list -p D:\Documents_on_D\anywhere_you_want\a_project\conda_env
```

Another issue is that your command prompt is now prefixed with the active environment's absolute path rather than the environment's name. This can make for some long and unwieldy prompts, as seen in the first line in Figure 2-17.

You can force conda to always use the environment name for the prompt by modifying the `env_prompt` setting in the `.condarc` file. This is the `conda` configuration file, an optional runtime configuration file that allows advanced users to configure various aspects of conda, such as which channels are searched for packages. You can read about it in the documentation at https://conda.io/projects/conda/en/latest/user-guide/configuration/index.html.

If you want to alter (or create) a `.condarc` file to shorten the long prefix in your shell prompt, use this command:

```
conda config --set env_prompt '({name})'
```