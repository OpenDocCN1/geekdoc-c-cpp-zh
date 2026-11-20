```
this.wage = wage;
this.hours = hours;
}

// set wage
public void setWage(double wage) {
if (wage < 0.0) { // validate wage
throw new IllegalArgumentException(
"Hourly wage must be >= 0.0");
}
this.wage = wage;
}

// return wage
public double getWage() { return wage; }

// set hours worked
public void setHours(double hours) {
if ((hours < 0.0) || (hours > 168.0)) { // validate hours
throw new IllegalArgumentException(
"Hours worked must be >= 0.0 and <= 168.0");
}
this.hours = hours;
}

// return hours worked
public double getHours() { return hours; }

// calculate earnings; override abstract method earnings in Employee
@Override
public double earnings() {
if (getHours() < 40) { // no overtime
return getWage() * getHours();
} else {
return 40 * getWage() + (getHours() - 40) * getWage() * 1.5;
}
}

// return String representation of HourlyEmployee object
@Override
public String toString() {
return String.format("Hourly employee: %s%n%s: $%,.2f; %s: %,.2f",
super.toString(), "hourly wage", getWage(),
"hours worked", getHours());
}
}
```

Fig. 10.6 | HourlyEmployee class extends Employee. (Part 2 of 2).

# 10.5.4 Concrete Subclass CommissionEmployee

Class CommissionEmployee (Fig. 10.7) extends class Employee (line 4). The class includes a constructor (lines 9–25) that takes a first name, a last name, a social security number, a