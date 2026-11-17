```
% str2double(get(hObject,'String')) returns contents of nopop as a
double
global Npop
Npop=str2double(get(hObject,'String'));
% --- Executes during object creation, after setting all properties.
function nopop_CreateFcn(hObject, eventdata, handles)
% hObject    handle to nopop (see GCBO)
% eventdata  reserved - to be defined in a future version of MATLAB
% handles    empty - handles not created until after all CreateFcns called
% Hint: edit controls usually have a white background on Windows.
%
%     if ispc && isequal(get(hObject,'BackgroundColor'),
%         get(0,'defaultUicontrolBackgroundColor'))
%         set(hObject,'BackgroundColor','white');
%     end
end
```

```
function nhl_Callback(hObject, eventdata, handles)
% hObject    handle to nhl (see GCBO)
% eventdata  reserved - to be defined in a future version of MATLAB
% handles    structure with handles and user data (see GUIDATA)
%
%     get(hObject,'String') returns contents of nhl as text
%     str2double(get(hObject,'String')) returns contents of nhl as a
double
global N_hl
N_hl=str2double(get(hObject,'String'));
% --- Executes during object creation, after setting all properties.
function nhl_CreateFcn(hObject, eventdata, handles)
% hObject    handle to nhl (see GCBO)
% eventdata  reserved - to be defined in a future version of MATLAB
% handles    empty - handles not created until after all CreateFcns called
% Hint: edit controls usually have a white background on Windows.
%
%     if ispc && isequal(get(hObject,'BackgroundColor'),
%         get(0,'defaultUicontrolBackgroundColor'))
%         set(hObject,'BackgroundColor','white');
%     end
end
```

```
function crosprob_Callback(hObject, eventdata, handles)
% hObject    handle to crosprob (see GCBO)
% eventdata  reserved - to be defined in a future version of MATLAB
% handles    structure with handles and user data (see GUIDATA)
%
%     get(hObject,'String') returns contents of crosprob as text
%     str2double(get(hObject,'String')) returns contents of crosprob as a
double
```