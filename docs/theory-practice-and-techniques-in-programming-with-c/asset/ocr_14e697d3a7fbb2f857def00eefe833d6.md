```
///////////////////////////////////////////////
class Distance //English Distance class
{
private:
int feet;
float inches;
public:
void setdist(int ft, float in) //set Distance to args
{ feet = ft; inches = in; }
void getdist() //get length from user
{
cout << "\nEnter feet:  "; cin >> feet;
cout << "\nEnter inches:  "; cin >> inches;
}
void showdist() //display distance
{ cout << feet << "\'-" << inches << "\""; }
};
///////////////////////////////////////////////
int main()
{
Distance dist1, dist2; //define two lengths
dist1.setdist(11, 6.25); //set dist1
dist2.getdist(); //get dist2 from user
//display lengths
cout << "\ndist1 = "; dist1.showdist();
```