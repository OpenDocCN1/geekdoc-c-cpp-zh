Enter y when prompted to accept the installation. Next, activate the new environment:

```
conda activate my_lab_env
```

To link this environment with the JupyterLab installation in the `base` environment, enter the following:

```
conda install ipykernel
```

Thanks to ipykernel, we didn't need to explicitly install Python in the environment. However, if you do need to use a specific version of Python in your project, you'll want to explicitly install it in the environment. Now, deactivate `my_lab_env`, which returns you to `base`:

```
conda deactivate
```

If JupyterLab is already installed in `base`, you can skip the next step. Otherwise, install JupyterLab using this command:

```
conda install -c conda-forge jupyterlab
```

To install a specific version, such as 3.1.4, you would use the following:

```
conda install -c conda-forge jupyterlab=3.1.4
```

Next, install the `nb_conda_kernels` package to `base`. You'll need to do this only once, so if you worked through Chapter 5, it should already be installed (you can check by running `conda list nb_conda_kernels` after activating the environment):

```
conda install nb_conda_kernels
```

The `nb_conda_kernels` package enables a Jupyter instance in an environment to automatically recognize any other environment that has the ipykernel package installed. It's this combination of `nb_conda_kernels` in the `base` environment and ipykernel in other conda environments that allows you to use a single installation of JupyterLab. To launch JupyterLab from the active `base` environment enter the following:

```
jupyter lab
```

This launches a local web server on your computer that displays the JupyterLab interface. Because it's running locally, you don't need an active internet connection. You'll need to leave your Prompt window or terminal open, however, as it's running a local server that lets you interact with your web browser.