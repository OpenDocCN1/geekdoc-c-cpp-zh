
The Titles page opens, displaying the default title for that particular task. To change the title, uncheck the **Use default text** option and type the new title in the text box. In this example, the title has been changed to “Volcanoes by &GroupVar.” When you are satisfied with the settings, click **Run**.

### Running the task

When you run the task, a window will open, asking you to specify a value for the prompt. In this window, the variable Type is being selected from a pull-down list of three possible grouping variables. Click **Run** to run the task.

![](img/caa880643b9b1d677e94baf955919bde_349_0.png)

In the Process Flow, you will see that the task icon now includes a question mark, ![icon](image), to show that the task uses a prompt.

**Results** Here are the results of the task. This is a List Data report organized by type of volcano. Notice that the value of the prompt (in this case Type) also appears in the title. Every time you run the task, you will be asked again to choose a grouping variable.

**Volcanoes by Type**

| Type | Volcano | Country | Height |
|---|---|---|---|
|  | Arthur's Seat | UK | 251 |
|  | Kenya | Kenya | 5199 |
| Caldera | Grimsvotn | Iceland | 1725 |
|  | Krakatau | Indonesia | 813 |
| Cinder Cone | Puy de Dome | France | 1464 |
| Complex | Vesuvius | Italy | 1281 |
| Shield | Kilauea | USA | 1222 |
|  | Mauna Loa | USA | 4170 |
|  | Nyamuragira | DR Congo | 3058 |
|  | Santorini | Greece | 367 |
|  | Warning | Australia | 1125 |
| Stratovolcano | Altar | Ecuador | 5321 |
|  | Barren Island | India | 354 |
|  | Elbrus | Russia | 5633 |
|  | Erebus |  | 3794 |
|  | Etna | Italy | 3260 |

## 12.5 Using Prompts in SAS Programs

The previous sections showed how to create prompts and use them in queries or tasks. This section shows how you can create flexible SAS programs by using the same prompts. Then when you run the SAS program, SAS Enterprise Guide will ask you to specify values for the prompts.

**Adding prompts to SAS programs** Here is a simple SAS program typed in a Program window in SAS Enterprise Guide.

![](img/caa880643b9b1d677e94baf955919bde_350_0.png)

This program uses both the data value prompt created in section 12.1 (&HeightCutoff) and the variable name prompt created in section 12.3 (&GroupVar). &HeightCutoff is used in a WHERE statement to select only rows where the values of the Height column are greater than or equal to the prompt value. &GroupVar is used in a TABLES statement so the data will be summarized based on the values of the grouping variable. Then both prompts are used again in the TITLE statements so that the values of the prompts will appear in the titles for the report.

**Setting the properties of the program** Because the prompts have been defined outside the program, you need to associate the prompts with the program. To do this, right-click the program icon in the Project Tree or Process Flow and select *Properties* from the pop-up menu. Then, in the Properties for Program window, click **Prompts** in the selection pane on the left to display the Prompts page. Click the **Add** button. The Select Prompts window will open.

![](img/caa880643b9b1d677e94baf955919bde_350_1.png)

The Select Prompts window lists all the prompts currently defined in the project. Hold down the control key (CTRL), and click the names of all the prompts used in the program. Then click **OK** to return to the Properties for Program window.

![](img/caa880643b9b1d677e94baf955919bde_351_0.png)

![](img/caa880643b9b1d677e94baf955919bde_351_1.png)

The prompts will appear in the Properties for Program window. This window shows that both the HeightCutoff and GroupVar prompts have been associated with this program. Click **OK** to save the changes and close the window.

![](img/caa880643b9b1d677e94baf955919bde_351_2.png)

### Running the SAS Program

To run the program, click **Run** in the Program window, or click the program icon in the Project Tree or Process Flow, and select **Program ▶ Run program-name On server-name** from the menu bar. When you do this, a window will open, asking you to specify values for each prompt. In this window, the cut-off height has been set to 1000, and the grouping variable has been set to Activity. If you are satisfied, click **Run**. In the Process Flow, you will see that the program icon now includes a question mark, ?, to show that the program uses a prompt.

![](img/caa880643b9b1d677e94baf955919bde_351_3.png)

### Results

This report is summarized by Activity, includes all the volcanoes over 1000 meters, and has custom titles.

## 12.6 Creating Prompts for Text Values

Earlier sections in this chapter showed how to create a prompt for a data value or a variable name, and how to use those prompts in a query, task, or program. This section shows how to create a prompt for a text value, and the next two sections show how to use this prompt in a project condition. The text value prompt and project condition in this example allow a user to choose which of two tasks to run.

To create a prompt, click the Prompt Manager icon in the Resources pane, or select View ▶ Prompt Manager from the menu bar, or click Prompt Manager in the Query Builder. The Prompt Manager will open. Click Add to open the Add New Prompt window.

![](img/caa880643b9b1d677e94baf955919bde_352_0.png)

**Naming the prompt** On the **General** tab of the Add New Prompt window, you specify a **Name**, **Displayed text**, and an optional **Description** for the new prompt. The name must be 32 characters or fewer in length; start with a letter or underscore; and contain only letters, numerals, and underscores. In this example, the prompt has the name **ChooseReport**, the displayed text is **Choose a report to run**, the description is **Select one option**, and the option **Requires a non-blank value** has been checked. Next click the **Prompt Type and Values** tab.

![](img/caa880643b9b1d677e94baf955919bde_352_1.png)

### Setting the prompt type and values

On the Prompt Type and Values tab, click the down-arrow on the box labeled **Prompt type**, and select an option from the pull-down list. For this example, select **Text**. When you select the prompt type, appropriate options will appear in the lower part of the window.

Click the down-arrow on the box labeled **Method for populating prompt**, and select the method. Users can type in a value, or choose from a static or dynamic list. For this example, choose **User selects values from a static list**. In the box labeled **Number of values**, select **Single value**.

For a static list, you must specify possible values for the prompt. To do this, click the **Add** button. Empty cells will appear in the area labeled **List of values**. Click a cell and type in the unformatted value and the formatted value for the first choice. Then click **Add** again, and type in the values for the second choice, and so on until you have typed in all the values you want to appear in the static list. For this example, the text prompt has two possible values: **MaliaReport**, which has a formatted value of **Report for Malia**, or **CarlosReport**, which has a formatted value of **Report for Carlos**.

When you have set all the properties for the prompt, click **OK**. The prompt you created will appear in the Prompt Manager window.

![](img/caa880643b9b1d677e94baf955919bde_353_0.png)

![](img/caa880643b9b1d677e94baf955919bde_353_1.png)

## 12.7 Using Prompts in Project Conditions

A project condition is an expression that is evaluated by SAS Enterprise Guide at run time. Any item that you can run in SAS Enterprise Guide can have a project condition associated with it. If the condition is true, then that item will run. If it is not true, then that item will not run.

Project conditions can be based on the value of a prompt, on a data value, or on the date or time when the project runs. So, for example, you could have a query that runs only if you choose it from a list of options, or a data set that is exported whenever a particular data value appears, or a report that runs only on Wednesdays. The example in this section creates a project condition based on the text value prompt created in the preceding section.

The project in this example contains three items that can be run: two List Data tasks and a Summary Tables task. The two List Data tasks have been renamed as Malia's List Data and Carlos' List Data. The project condition will prompt the user to choose which of the two List Data tasks to run.

![](img/caa880643b9b1d677e94baf955919bde_354_0.png)

To apply a project condition to an item in a Process Flow, right-click the icon for that item, and select Condition ▶ Add from the pop-up menu. A Conditional Processing window will open. For this example, the Conditional Processing window has been opened by right-clicking the icon for Malia's List Data.

In the Conditional Processing window, click Add to open the Add a Condition window.

![](img/caa880643b9b1d677e94baf955919bde_354_1.png)
