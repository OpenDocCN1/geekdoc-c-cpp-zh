
Callback later, (3) Hook the target applications. (4) If it is Mouse Event, Experimental State Feedback Mechanism will continually recognize the components and then record the information. If it is Keyboard Event, ESFM will record the information directly. If the information hooked corresponds to the Check Point which was designed, CSEP will send the next Check Point number to the mechanism of Check Point. Finally, it will use CallNextHookEx function to transmit the message to the next Hook, or the total Event can end up here.

After introduce the ESFM's framework, we'll introduce the detail of ESFM successively. From Figure 2, we can see that ESFM has 3 components as following:

- (1) Callback function: it is the core of ESFM. In the Callback function, there are 2 recognition modules: Mouse recognition module and Keyboard recognition module. There are explanations for each module and its method to recognize:
- Keyboard recognition module: This module can intercept the events caused by keyboard. After hooking the keyboard's information, first it uses the GetKeyboardState() to acquire the current state of the keyboard. Then, it uses UpdateKeyState() to refresh the state of mouse. And after that, it uses GetKeyNameText() to obtain the button on the keyboard which the user had just pressed. Finally, using the library which C++ provided, isalpha() and isdigit() it can determine what kind of the function did user pressed on the keyboard.
- Mouse recognition module: This module can intercept the events caused by mouse, and can recognize by windows or by grid calculation. After hooking the mouse's information, first it uses GetCursorPos() to acquire the position which the mouse had just clicked, and uses WindowFromPoint() to acquire the position which the mouse had just clicked. According to the window code which the mouse had just clicked. According to the window code, the module uses GetClassName() and GetWindowText() to find out the window's classification name and the window's context. And then, it can recognize the detail component according to the window's classification name. The method and the message used in recognition are listed as Table 1.
- Mouse recognition module – Grid Recognition:

We propose the new method “Grid Recognition” here, it can calculate the position where the user had just clicked when the application cannot be utilized by the event recognition. It mainly recognizes the coordinates on x and y axis, and defined 1*1 as an element. And then it will scope a range that mouse will clicked within this range by user. For example, our screen's resolution is 1024*768, then we let x=0, y=0 be the upper left corner and x=1024, y=768 be the lower right corner. The steps of calculation is as following: (a) Obtaining the object's size and calculate the object's width and height. (b) Average component size = object size / Numbers of components in an object. (c) Determine the mouse click position whether is in the range.

The instances of Grid Recognition are just as Figure 3 and Figure 4. The applications which are like GTK in Figure 3, we only can acquire the window's size. The accuracy is depended on the boundary settings in ESFM and it differ from different ESFM users. However, the applications like Figure 4, we can 100% recognize the position which mouse had clicked.

| # | Class Name | Function | Control Messages |
|---|---|---|---|
| 1 | Toolbar Window32 | Send Message | TB_BUTTONCOUNT |
| | | Grid Recognition | TB_GETTOOLITEM |
| 2 | SysTab Control32 | Send Message | TCM_GETCURSEL |
| 3 | SysList View32 | Send Message | LVM_GETNEXTITEM |
| | | | TVM_GETITEM |
| 4 | SysTree View32 | Send Message | TVM_GETNEXTITEM |
| 5 | Button | Get Window Text | |
| 6 | Combo Box | Send Message | LB_GETCURSEL |
| | | | LB_GETTEXT |
| 7 | XButton | Get Window Text | |
| 8 | #32768 (Menu) | Grid Recognition | |
| 9 | CtrlNotifySink | Get Window Text | |
| 10 | Edit | Get Window Text | |
| 11 | Scintilla | Get Window Text | |

![](img/207b1156b3e1975e9436d1783250becc_687_0.png)

Figure 3 the Grid Recognition method used on GTK applications

![](img/207b1156b3e1975e9436d1783250becc_687_1.png)

Figure 4 the Grid Recognition method used on native Windows' applications

- (2) Check Point Transmission: It is an important function in ESFM shown in Figure 5. When CSEP user correctly operates the current experimental steps, it will send the message of next experimental steps “group N go” to the virtual agent (Vagent), the Vagent’s client-side code will connect to the Vagent’s server-side code which is in the CSEP server. After the connection is established and the message is sent, CSEP will show the next experimental steps on user’s browser. Repeat this Check Point Transmission mechanism until the user correctly finishes the experiment.

![](img/207b1156b3e1975e9436d1783250becc_688_0.png)

- (3) Operation Information Recording: This function records all the user's behavior on the virtual machine, including the operation code (L=left click, R=right click, K=keyboard button press), user's ID, operation time, basic classification name and window's content, detail components and whether send the Check Point or not. The record lineage is shown as Figure 6, the text is taken Cain & Abel for instance.

![](img/207b1156b3e1975e9436d1783250becc_688_1.png)

## 3.2 The process of Experimental State Feedback Mechanism and the expansion way

The following Figure 7 shows the whole ESFM process.

![](img/207b1156b3e1975e9436d1783250becc_688_2.png)

From Figure 7, we can see that the ESFM process starts from "install Hook", after that, it will hook the operation events. According to the events being hooked, we can classify the forward process into 2 types: Keyboard Process and Mouse Process. First we introduce Mouse Process, when ESFM intercepts the mouse events, ESFM will acquire the window's information and determine the object information and operation recording furthermore. After determine the object information, ESFM will judge whether the information hooked correspond to the Check Point or not, and record it into log. If they correspond, Vagent's client-side code will send the Check Point information to Vagent's server-side code in CSEP. Otherwise, ESFM will turn back to the process of hooking user's behaviors, hook the user events again. On the other hand, Keyboard Process is much easier to process the events. After ESFM hooks the keyboard events, ESFM will obtain keyboard information and record the operation data. Then, ESFM will judge whether the information hooked correspond to the Check Point or not, just the same as the Mouse Process.

## 3.3 The state variation of Experimental State Feedback Mechanism

Besides the mechanism designed and the architecture process mentioned before, ESFM may intercept many different cases of user behaviors when the user does the case on our CSEP. We can indicate these states which ESFM’s state variation, input and output by Figure 8. The condition of state transition by “Yes” or “No” in Figure 8, and the content of input and output, these are shown in Table 2 and Table 3.

![](img/207b1156b3e1975e9436d1783250becc_689_0.png)

Figure 8 The State Diagram of Experimental State Feedback Mechanism

Table 2 the “Yes” state transition condition and the content of input and output in Figure 8

| State | Input | Output |
|---|---|---|
| Initial | | Operation recording |
| Check Point 2 | groupNum = 1 | Operation recording , groupNum = 2 |
| Check Point 3 | groupNum = 2 | Operation recording , groupNum = 3 |
| Check Point 4 | groupNum = 3 | Operation recording , groupNum = 4 |
| Check Point 5 | groupNum = 4 | Operation recording , groupNum = 5 |
| Check Point n | groupNum = 5 | Operation recording , groupNum = n |
| Finish the Case | groupNum = n | Operation recording |

Table 3 the “No” state transition condition and the content of input and output in Figure 8

| State | Input | Output |
|---|---|---|
| Initial | groupNum ≠ 1 | Operation recording |
| Check Point 2 | groupNum ≠ 2 | Operation recording , groupNum = 1 |
| Check Point 3 | groupNum ≠ 3 | Operation recording , groupNum = 2 |
| Check Point 4 | groupNum ≠ 4 | Operation recording , groupNum = 3 |
| Check Point 5 | groupNum ≠ 5 | Operation recording , groupNum = 4 |
| Check Point n | groupNum ≠ n | Operation recording , groupNum = 5 |
