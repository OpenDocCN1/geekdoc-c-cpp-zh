```
```cpp
private:
    double radius;       // radius of cylinder
    double height;       // height of cylinder
public:
    double getVolume(void) {
        return M_PI * radius * radius * height; // M_PI defined in <cmath>
    }
    void setRadius(double r) {
        radius = r;
    }
    void setHeight(int h) {
        height = h;
    }
    // Overload + operator to add two Cylinder objects.
    Cylinder operator+(const Cylinder &c) {
        Cylinder cylinder;
        cylinder.radius = this->radius + c.radius;
        cylinder.height = this->height + c.height;
        return cylinder;
    }
    // Overload - operator to subtract two Cylinder objects.
    Cylinder operator-(const Cylinder &c) {
        Cylinder cylinder;
        cylinder.radius = this->radius - c.radius;
        cylinder.height = this->height - c.height;
        return cylinder;
    }
    // Overload - operator > (greater than of two Cylinder objects.
    bool operator>(const Cylinder &c) {
        Cylinder cylinder; double vol0, vol1;
        vol0 = this->getVolume();
        vol1 = cylinder.getVolume();
        if (vol0 > vol1) return true;
        else return false;
    }
};
int main() {
    Cylinder cylinder1, cylinder2, cylinder3;
    double volume = 0.0;
    // cylinder1 and cylinder2 initialization
    cylinder1.setRadius(5.0); cylinder1.setHeight(5.0);
    cylinder2.setRadius(4.0); cylinder2.setHeight(10.0);
    // get and print volumes of cylinder1 and cylinder2
    volume = cylinder1.getVolume();
```
```