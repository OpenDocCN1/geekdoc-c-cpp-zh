```
```cpp
void read() {
cout<<"<"nEnter distance in metre : "; cin>>m;
}
void print() {
cout<<"<"nDistance in metres is "<<<m<<"m\n";
}
float getm() {
return m;
};
class dcm
{
private:
float cm;
public:
dcm() {
cm = 0;
}
dcm(dm obj) {
cm = obj.getm() * 100;
}
void read() {
cout<<"<"nEnter distance in centi metre : ";
cin>>cm;
}
void print() {
cout<<"<"nDistance in centi metres is "<<<cm<<"cm\n";
}
operator dm() {
dm t=cm/100;
return t;
}
};
void main()
{
dm m1;
dcm cm1;
m1.read();
cm1 = m1; // cm1 = dcm(m1);
cm1.print();
cm1.read();
m1 = cm1; // m1 = dm(cm1);
m1.print();
}
```
```

# 7 INHERITANCE PROGRAMS