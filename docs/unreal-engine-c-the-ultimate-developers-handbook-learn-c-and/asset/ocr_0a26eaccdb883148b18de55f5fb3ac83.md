```
}
float Character::GetPower()
{
    return Power;
}
```

```
void Character::SetAttributes(std::string name, int level, float power)
{
    SetName(name);
    SetLevel(level);
    SetPower(power);
}
```

```
void Character::PrintAttributes()
{
    std::cout << "Name: " << Name << std::endl;
    std::cout << "Level: " << Level << std::endl;
    std::cout << "Power: " << Power << std::endl;
}
```

We have created three overloads of the constructor. The first takes no parameters and assigns default values to the private member variables. The second takes a string and assigns its value to Name . The third takes three input parameters and assigns them to the corresponding member variables. You may have noticed the strange line ~Character(); . This is known as a destructor . A destructor runs when an object is deleted, and is usually used to take care of any clean up that needs to be done, such as deleting dynamically allocated member variables (of which this class has none). We simply print a message to the screen to let the world know the current Character has been destroyed. We also have standard getters and setters for the three private variables. We then created a setter function SetAttributes , which sets all three member variables in one fell swoop. This is the function used in the constructor which takes three inputs. Notice that in the signature for SetAttributes we have set default values for the inputs. This can be done by using the