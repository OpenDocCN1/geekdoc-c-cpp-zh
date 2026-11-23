# FIGURE 26-11

The first template, SQL Server Database Project, is the legacy template. There is also a ReadyRoll SQL Server Database Project available. Provide an appropriate project and solution name and click OK to create the project.

> NOTE
> 
> If you don’t see the ReadyRoll project in the list, then use the Visual Studio Installer to install the ReadyRoll components. You can find them in the list of Individual Components in the Visual Studio Installer. See Chapter 1, “A Quick Tour,” for more details.

The project that is created can be seen in the Solution Explorer in Figure 26-12.

![](bbox=[0.308, 0.428, 0.688, 0.69])

# FIGURE 26-12

The project itself consists mostly of three folders: Migrations, Post-Deployment, and Pre-Deployment. Into each of these folders you will place (or generate) SQL scripts that will be executed at various points in the process. The Pre- and Post-Deployment scripts will be executed before and after the database deployment, respectively. The Migration scripts are run between those two, as they form the actual deployment. Once the project has been created, the next step is to connect it to a