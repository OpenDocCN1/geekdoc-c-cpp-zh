# # 5 Constructing Connections

# ## 5.1 INTRODUCTION

Connection objects are used to connect and transfer signal data between model blocks. A connection involves a tail and a head point, including an arrowhead that indicates the direction of signal flow. Appendix B presents a single document interface application that allows a user to simply draw lines with arrowheads attached, on the screen using the mouse. The developer is encouraged to read this material that is actually based on the work of Chapman [1], before commencing the development presented herein to extend the DiagramEng project.

# ## 5.2 ADDING CONNECTIONS TO THE DiagramEng PROJECT

The drawing of connections has been shown to work for the structurally simple Exp10 project, presented in Appendix B, involving the main classes: CExp10App, CExp10Doc, CExp10View, and CConnection. In the DiagramEng project, the CDiagramEngDoc class contains a "m_SystemModel" object of type CSysModel, which itself contains the connection list, "list<CConnection*> m_1stConnection"; it also contains the familiar block list, "list<CBlock*> m_1stBlock", discussed in previous chapters. Hence, there is an extra level of structure that needs to be taken into consideration; i.e., some of the functions that are appeared in the CExp10Doc class of the Exp10 project (Appendix B) will appear in the CSysModel class of the DiagramEng project, since the latter class directly has, as a member object, the connection list, "m_1stConnection".

The general steps to add CConnection objects to the DiagramEng project are listed as follows, where specific details are presented in the sections that follow.

+   1. Augment the CConnection class
+   2. Add a function to add the connection to the list
+   3. Add a function to get the connection list
+   4. Add an OnButtonDown() function
+   5. Add an OnMouseMove() function
+   6. Add an OnButtonUp() function
+   7. Draw connections
+   8. Build and run the application

# ## 5.2.1 AUGMENT THE CConnection CLASS

The CConnection class should be augmented to accommodate for model connections. Change the existing private (double-typed) member variables of the CConnection class, named, "start_pt" and "end_pt", to two CPoint members, "m_ptFrom" and "m_ptTo", respectively. In addition, add a new public constructor to the CConnection class with the prototype, CConnection::CConnection(CPoint ptFrom, CPoint ptTo), and edit the function as shown in the following to construct a CConnection object using the starting and ending points, "ptFrom" and "ptTo", respectively.