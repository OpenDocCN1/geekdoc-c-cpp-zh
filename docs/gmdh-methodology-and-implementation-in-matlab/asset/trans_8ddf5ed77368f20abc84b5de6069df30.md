

```
N.Generation=str2double(get(hObject,'String'));

% --- Executes during object creation, after setting all properties.
function none_CreateFcn(hObject, eventdata, handles)
% hObject    handle to none (see GCBO)
% eventdata  reserved - to be defined in a future version of MATLAB
% handles    empty - handles not created until after all CreateFcns called

% Hint: edit controls usually have a white background on Windows.
%       See ISPC and COMPUTER.
if ispc & isequal(get(hObject,'BackgroundColor'),
get(0,'defaultUicontrolBackgroundColor'))
    set(hObject,'BackgroundColor','white');
end
```

```
function nted_Callback(hObject, eventdata, handles)
% hObject    handle to nted (see GCBO)
% eventdata  reserved - to be defined in a future version of MATLAB
% handles    structure with handles and user data (see GUIDATA)

% Hint: get(hObject,'String') returns contents of nted as text
%       str2double(get(hObject,'String')) returns contents of nted as a
double
global N.Prediction
N.Prediction=str2double(get(hObject,'String'));
% --- Executes during object creation, after setting all properties.
function nted_CreateFcn(hObject, eventdata, handles)
% hObject    handle to nted (see GCBO)
% eventdata  reserved - to be defined in a future version of MATLAB
% handles    empty - handles not created until after all CreateFcns called

% Hint: edit controls usually have a white background on Windows.
if ispc & isequal(get(hObject,'BackgroundColor'),
get(0,'defaultUicontrolBackgroundColor'))
    set(hObject,'BackgroundColor','white');
end
```

```
function firstseed_Callback(hObject, eventdata, handles)
% hObject    handle to firstseed (see GCBO)
% eventdata  reserved - to be defined in a future version of MATLAB
% handles    structure with handles and user data (see GUIDATA)

% Hint: get(hObject,'String') returns contents of firstseed as text
%       str2double(get(hObject,'String')) returns contents of firstseed as
a double
global first_seed
first_seed=str2double(get(hObject,'String'));
```

```
% --- Executes during object creation, after setting all properties.
function firstseed_CreateFcn(hobject, eventdata, handles)
% hobject    handle to firstseed (see GCBO)
% eventdata  reserved - to be defined in a future version of MATLAB
% handles    empty - handles not created until after all CreateFcns called

% Hint: edit controls usually have a white background on Windows.
%       See ISPC and COMPUTER.
if ispc & isequal(get(hobject,'BackgroundColor'), ...
   get(0,'defaultUicontrolBackgroundColor'))
    set(hobject,'BackgroundColor','white');
end
```

![](img/daa8dcd2f00ff4b3696b74df18c75074_236_0.png)

下面的命令展示了如何创建菜单。

```
function File_Callback(hobject, eventdata, handles)
% hobject handle to File (see GCBO)
% eventdata reserved - to be defined in a future version of MATLAB
% handles structure with handles and user data (see GUIDATA)
%
------------------------------------------------------------
function Open_Callback(hobject, eventdata, handles)
% hobject handle to Open (see GCBO)
% eventdata reserved - to be defined in a future version of MATLAB
% handles structure with handles and user data (see GUIDATA)
%
information = uigetfile('*.m');
if ~isequal(information, 0)
Open(information);
run information
end
%
------------------------------------------------------------
function Exit_Callback(hobject, eventdata, handles)
% hobject handle to Exit (see GCBO)
% eventdata reserved - to be defined in a future version of MATLAB
% handles structure with handles and user data (see GUIDATA)
%
exit
%
------------------------------------------------------------
function Print_Callback(hobject, eventdata, handles)
% hobject handle to Print (see GCBO)
% eventdata reserved - to be defined in a future version of MATLAB
% handles structure with handles and user data (see GUIDATA)
```

在此步骤中，我们需要根据以下三种方法选择系数计算方法。

![](img/daa8dcd2f00ff4b3696b74df18c75074_237_0.png)

```matlab
function SNE_Callback(hObject, eventdata, handles)
% hObject handle to SNE (see GCBO)
% eventdata reserved - to be defined in a future version of MATLAB
% handles structure with handles and user data (see GUIDATA)
% Hint: get(hObject,'Value') returns toggle state of SNE
global metfocal
if get(hObject,'Value')
metfocal=2;
title('SNE Method','Color','R')
else title('')
end
% --- Executes on button press in SVD.
function SVD_Callback(hObject, eventdata, handles)
% hObject handle to SVD (see GCBO)
% eventdata reserved - to be defined in a future version of MATLAB
% handles structure with handles and user data (see GUIDATA)
% Hint: get(hObject,'Value') returns toggle state of SVD
global metfocal
if get(hObject,'Value')
metfocal=1;
title('SVD Method','Color','R')
else title('')
end
% --- Executes on button press in LM.
function LM_Callback(hObject, eventdata, handles)
% hObject handle to LM (see GCBO)
% eventdata reserved - to be defined in a future version of MATLAB
% handles structure with handles and user data (see GUIDATA)
% Hint: get(hObject,'Value') returns toggle state of LM
global metfocal
if get(hObject,'Value')
metfocal=3;
title('LM Method','Color','R')
else title('')
end
```

LM算法需要为待估计参数提供初始猜测值（IG）。我们为初始猜测选择a=10、b=1、c=35、d=4、e=5和f=75的值。用于优化参数的LM算法主代码如下所示：

```
global IG
global N_Prediction
global informations
IG=[10 1 35 4 5 75];
run c:\Users\MATLAB\information;
[Rinputs,Cinputs]=size(informations);
for i=1:Cinputs-2
xin(:,i)=informations(:,i+1);
end
informations(:,Cinputs)
y='y';
Y=[qe1_mb]=size(xin);
Xin_col=amb;
global N_trn
N_trn=qe1-N_Prediction
tic
cc
global metofcal
cc
global N_pop
XL_pop=50*input('no pop:');
global N_HL
XL_HL=2*input('Hidden Layer:');
global pc
pc=0.5*input('crossover prob.');
global pm
pm=1*input('Mutation prob.');
global N_Generation
XL_Generation=150*input('Generation:');
XL_Prediction=5*input('Prediction:');
%metofcal=1
input('first seed 1 or 2 or 3:')
first_seed
gfirst_seed=400*input('seed:');
[y,bestfitness,final]=main2
(informations,N_pop,N_HL,pc,pm,N_Generation,N_Prediction,metofcal,first_seed);
```

下一步是评估种群中的个体。所选个体将不做更改地复制到下一代（即新种群）。为了改进结果，应使用交叉和变异来修改所选个体。该函数在染色体的两个基因之间随机定义一个交叉点，并使用单点交叉生成两个新的临时染色体。

```matlab
function crosspop=crossno(nopc,pc,prob,sortpop,maxlen,xreg,qwe,y,seed)
seed=rand(2*1e6+seed);
crosspop=sortpop;
bcrosspop=sortpop;
mncross=fix(pc*nopc/5);
jk1=1;
beforesele(1)=0.5;
ret=2;
while jk1<=mncross
pl(j1)=0;pl(2)=0;
jk=1;
while (pl(1)==pl(2))|(jk==1)
seed=rand(2*1e6+seed);
for hax=1:2
sel(hax)=sel2(1e6*seed);
rc(ha)=seed;
end
rc=sort(rc);
fi=1;
i=1;
while fi<2
if rc(fi)<prob(i)
bcrosspop(fi,1:maxlen)=sortpop(i,1:maxlen);
pl(fi)=i;
fi=fi+1;
beforesele(jk)=ii;
ii=0;
end
ii=ii+1;
end
[nn,mm]=size(find(beforesele==pl(1)));
[nn,mn]=size(find(beforesele==pl(2)));
if (mn>1)&(mn>1)
else
jk=2;
end
beforesele(ret)=pl(1);
beforesele(ret+1)=pl(2);
ret=ret+2;
end
end
[n,v]=find(bcrosspop(1,:));
[mn,mn,vvl]=find(bcrosspop(2,:));
[n,al]=size(v);
[n,mn]=size(vv);
ret=mn
n=mn;
end

k=n;

if k==maxlen
    k=1;
end
seed=rand(1e6*seed);
cu=ceil(1*seed);
cu=cu+1;
sav=bcrosspop(1,:);
bcrosspop(1,cu:maxlen)=bcrosspop(2,cu:maxlen);
bcrosspop(2,cu:maxlen)=sav(1,cu:maxlen);
jp=1;
[b1,i1]=find(bcrosspop(iy,j)==bcrosspop(1,1));
[io,jo,cv]=find(bcrosspop(iy,:));
[m,n]=size(cv);
[mn,nn]=size(BB1);
B2=find(bcrosspop(iy+1,:)==bcrosspop(2,1));
[1,cv2]=find(bcrosspop(iu+1,:));
[m,n2]=size(cv2);
[mn2,nn2]=size(B22);
if (m==n2)&(mn2==mn2)
    jk1=jk1+1;
    bcrosspop(pl(1),:)=bcrosspop(1,:);
    bcrosspop(pl(2),:)=bcrosspop(2,:);
end
end
clear beforesele
```

该函数遍历染色体中的所有基因，并根据变异概率变量以概率pmut翻转相应的位。要实现变异，请输入以下代码：

```
function mutpop=muta(pop,len,npop,ninp,pam,maxlen,sortpop,prob,seed)
seed=rand(1e6*seed);
mutpop=sortpop;
mut=ceil(pam*pop);
for j=1:mut
seed=rand(1e6*seed);
nmp=ceil(popnpran(1e6*seed));
end
for zx=1:mut
for ia=1:len(zx)
seed=rand(1e6*seed);
poi=ceil(ninpran2(1e6*seed));
mutpop(zx,ia)=poi;
end
end
end
function [sortpop,prob]=propop(npop,fit,sortfit,pop,maxlen)
```

