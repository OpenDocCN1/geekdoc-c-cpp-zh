# 9.4 SUMMARY

Blocks placed on the palette can be double-clicked in order to generate a dialog window to allow the user to enter block-based parameters. A function titled CDiagramEngView::OnButtonDlgClick() is added to process double-left-click events and this calls a CDiagramEngDoc::DoubleLeftClickBlock() method which in turn calls a CBlock-derived BlockDlgWndParameterInput() function for the clicked block to accept block parameter input. To add dialog window based functionality, six key steps are required: (1) insert a new dialog window and add controls, (2) attach a class to the dialog window, (3) attach variables to the dialog window controls, (4) add functionality to the dialog window buttons, (5) add functionality to initialize the variables, and (6) add the overriding BlockDlgWndParameterInput() function to the derived block class.

# REFERENCES

+   1. Microsoft Developer Network Library Visual Studio 6.0, Microsoft® Visual Studio™ 6.0 Development System, Microsoft Corporation, 1998.
+   2. Simulink® 6, Using Simulink, MATLAB® SIMULINK®, The MathWorks Inc., Natick, MA, 2007.
+   3. Ogata, K., Modern Control Engineering, 4th edn, Prentice Hall, Upper Saddle River, NJ, 2002.
+   4. MATLAB®, The MathWorks Inc., Natick, MA, 2007.