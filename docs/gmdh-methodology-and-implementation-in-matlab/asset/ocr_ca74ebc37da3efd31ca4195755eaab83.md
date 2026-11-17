in the calling workspace. If a MATLAB script is called from the command line, the variables are stored in the base workspace. The contents of this workspace can be seen by using the global command. We cannot work directly in the global workspace, but variables in another workspace can be declared global using the GLOBAL command.

str2double converts the string to the MATLAB® double-precision representation. The string can contain digits, a comma (thousands separator), a decimal point, a leading + or - sign, an "e" preceding a power of 10 scale factor, and a complex unit. The commands below show how to use functions.

```
% --- Executes just before Fitting is made visible.
function OpeningFcn(hObject, eventdata, handles, varargin)
% This function has no output args, see OutputFcn.
% hObject handle to figure
% eventdata reserved - to be defined in a future version of MATLAB
% handles structure with handles and user data (see GUIDATA)
% varargin command line arguments to Fitting (see VARARGIN)
% Choose default command line output for Fitting
handles.output = hObject;
```

```
% Update handles structure
guidata(hObject, handles);
% UIWAIT makes Fitting wait for user response (see UIRESUME)
% uiwait(handles.figure1);
```

```
% --- Outputs from this function are returned to the command line.
function varargout = Fitting_OutputFcn(hObject, eventdata, handles)
% varargout cell array for returning output args (see VARARGOUT);
% hObject handle to figure
% eventdata reserved - to be defined in a future version of MATLAB
% handles structure with handles and user data (see GUIDATA)
% Get default command line output from handles structure
varargout{1} = handles.output;
```

```
function nopop_Callback(hObject, eventdata, handles)
% hObject handle to nopop (see GCBO)
% eventdata reserved - to be defined in a future version of MATLAB
% handles structure with handles and user data (see GUIDATA)
% Hints: get(hObject,'String') returns contents of nopop as text
```