# 1.3 Projects

In SAS Enterprise Guide, all the work you do is organized into projects. A project is a collection of related data, tasks, results, programs, and notes. Projects help you by keeping track of everything, even if your data are scattered in many directories or on more than one computer. That way, when you come back to an old project six months or a year later, you won't be left wondering which data sets you used or what reports you ran.

You can have as many projects as you like, and you can use a data set over and over again in different projects, so there is a lot of flexibility. However, you can have only one project open at a time. Also, if you share a project file with someone else, that person must have access to your data files and any other items you reference.

To create a new project, select File > New > Project from the menu bar. To open an existing project, select File > Open > Project and navigate to your project.

# Project Tree and Process Flow

The Project Tree window displays projects in a hierarchical tree diagram, while the Process Flow window displays projects using a process flow diagram. In either window, the items in your project are represented by icons, and connected to show the relationship between items. Here are examples of a Project Tree and a Process Flow showing the same project. This project contains several types of items: data, tasks, results, a program, and a note.

![](bbox=[0.23, 0.44, 0.73, 0.62])

+   - **Data** Data files in a project may be SAS data tables, raw data files, or files from other databases or applications, such as Microsoft Excel spreadsheets. Projects contain shortcuts to data files, not the actual data. If you delete a project, your data files will still exist. This icon represents a SAS data table.

+   - **Tasks** Tasks are specific analyses or reports that you run, such as List Data or Bar Chart. Every time you run a task, SAS Enterprise Guide adds an icon representing that task. This icon represents the Bar Chart task.

+   - **Results** Results are the reports or graphs produced by tasks you run. Results are represented by icons labeled with the type of output (SAS Report, HTML, PDF, RTF, or text) and the name of the task. This icon represents output in SAS Report format.