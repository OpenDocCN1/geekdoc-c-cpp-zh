```
{
protected :
int fa;
public :
void input_f()
{
cout <<"Enter the value for fa :=";
cin >> >fa;
}
}
class second :public first
{
protected :
int sa;
public :
void input_s()
{
input_f() ;
cout <<"Enter the value for sa :=";
cin >> >sa;
}
}
class third :public second
{
protected :
int ta;
public :
void input_t()
{
input_s() ;
cout <<"Enter the value for ta :=";
cin >> >ta;
}
}
void show()
{
cout <<"Data of class first fa : =" << <fa <<endl;
cout <<"Data of class second sa : =" << <sa <<endl;
cout <<"Data of class third ta : =" << <ta <<endl;
}
```