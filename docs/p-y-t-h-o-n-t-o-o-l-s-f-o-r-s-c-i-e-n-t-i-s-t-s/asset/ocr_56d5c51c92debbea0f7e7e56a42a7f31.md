Enter y when prompted to accept the installation. Next, activate the new environment:

```
conda activate my_jupe_env
```

To link this environment with the Jupyter Notebook installation in the base environment, use the following:

```
conda install ipykernel
```

Because we're using the ipykernel package, we don't need to explicitly install Python in the environment. However, if you do need to use a specific version of Python in your project, you'll need to install it in the environment.

Now, deactivate my_jupe_env, which returns you to base, and then install the nb_conda_kernels package (you'll need to do this only once):

```
conda deactivate
conda install nb_conda_kernels
```

The nb_conda_kernels package enables a Jupyter instance in an environment to automatically recognize any other environment that has the ipykernel package installed. It's this combination of nb_conda_kernels in the base environment and ipykernel in other conda environments that allows you to use a single installation of Jupyter Notebook.

To start Notebook from base you'll need to enter this:

```
jupyter notebook
```

This starts a local web server on your computer that displays the Jupyter dashboard. Because it's running locally, you don't need an active internet connection. You'll need to leave your Prompt window or terminal open, however, because it's running the local server for Notebook that lets you interact with your web browser.

# Your First Jupyter Notebook

To begin, let's work through an example. In this case, we'll use a notebook to summarize the eruption cycle of the famous Old Faithful geyser in Yellowstone National Park. We'll load some data, prepare it, plot it, and then add a decorative image.

If you launched Notebook in the previous sections, your browser opened a dashboard page like the one in Figure 5-2. Shut it down now using the Quit button in the upper-right corner of the page, and then close the browser tab. If Navigator is open, close it by selecting File ▸ Quit.