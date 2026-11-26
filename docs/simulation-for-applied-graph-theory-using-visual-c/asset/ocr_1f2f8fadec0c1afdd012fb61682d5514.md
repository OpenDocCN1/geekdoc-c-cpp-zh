The initial output in the drawing area of Figure 9.4 has a red square in the middle (shown on Windows) to represent the center of the antenna. Both transmission and reception of bounced signals are assumed to be based on this point. Input is first entered in an edit box as the number of sensors that need to be detected. The input becomes active once the GenerateTarget button is pressed, which produces sensors as small dark boxes in the drawing area.

The simulation is performed starting at time t = 0, and this value increases by one by pressing the Omnidirectional or Directional buttons. The Omnidirectional button activates the antenna for a full circle sweep at the indexed radius. The Directional button sweeps the sector, which starts at angle α from the x-axis for angular coverage of θ at the indicated radius. In Figure 9.4, the drawing area displays output at time t = 2 on directional antenna of radius 3 units in the sector, which starts at α = 270° and sweeps for θ = 80°. Three targets are covered in the sector, namely, u1α, u1θ and u2θ. The targets are listed in the list view window together with earlier sweeps at t = 0 (omnidirectional with radius of 4 units) and t = 1 (directional with α = 0°, θ = 80° and a radius of 4 units).

Code9A has Code9A.h and Code9A.cpp as the source files. A single class called CCode9A is used in the application. Table 9.1 lists the variables and objects used in this project. The targets in this application are represented as the array u_i, which is an object in the structure TARGET. The target u_i is displayed in the drawing area with the Cartesian home coordinates declared as CHome and the corresponding Windows coordinates as WHome. The Cartesian coordinates are declared through the structure PT. COrigin is the location of the antenna in Cartesian coordinates while WOrigin is the corresponding Windows coordinates. The number of targets is m out of which z is detected. The targets are numbered in order to differentiate one from another. The detected target number at time t is denoted as Q[t][i].

Input consists of the edits eAlpha and eTheta for the starting and sectorial angles, respectively. For antenna coverage eW is the input for the number of targets while eRadius is the range of coverage in the directional antenna. The output is the drawing area bounded by home and end. Output is also produced in the list view window through table.

| Variable | Type | Description |
|---|---|---|
| alpha, beta, theta | double | Starting, ending, and the sectorial angle in the sweep, respectively |
| bCompute, bTarget, bGraph | CButton | Buttons for Compute, Generate Targets, and New Graph, respectively |
| bOmni, bDir | CButton | Buttons for omnidirectional and directional transmissions, respectively |
| CHome, CEnd | PT | Windows top-left and bottom-right points, respectively, of the drawing area |
| COrigin, WOrigin | PT, CPoint | The Cartesian and Windows coordinates of the antenna, respectively |
| eW, eRadius | CEdit | Edit boxes for the number of targets and range of transmission, respectively |
| eAlpha, eTheta | CEdit | Edit boxes for the starting angle and sectorial angle, respectively |
| home, end | CPoint | Cartesian top-left and bottom-right points, respectively, of the drawing area |
| m, z | int | Total number of targets and number of targets detected, respectively |
| Q[t][i] | int | Target number i at timeslot t |
| radius | double | Radius of transmission of the antenna |
| t | int | Timeslot for the simulation |
| table | CListCtrl | List view window for displaying Q[t][i] |
| u[i] | TARGET | Target i |