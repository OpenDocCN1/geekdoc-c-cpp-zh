```
void load(string fileName) {
    ifstream myfile;
    myfile.open(fileName);
    if (myfile.is_open()) {
        int type_as_int, count = 0;
        string name, breed;
        PetType type;
        Container* container_traverser = head;
        myfile >> count;
        for (int i = 0; i < count; i++) {
            Container* new_node = new Container();
            myfile >> name;
            myfile >> breed;
            myfile >> type_as_int;
            type = (PetType)type_as_int;
            if (type == dog)
                new_node->pet = new Dog(name, breed, type);
            else
                new_node->pet = new Cat(name, breed, type);
            new_node->next = NULL;
            if (head == NULL) {
                new_node->next = head;
                head = new_node;
            }
            else {
                container_traverser = head;
                while (container_traverser->next != NULL)
                    container_traverser = container_traverser->next;
                container_traverser->next = new_node;
            }
        }
        myfile.close();
    }
}
```

# Pet.cpp

```
#include "Pet.h"
Pet::Pet(string pet_name, string pet_breed, PetType pet_type) {
    name = pet_name;
    breed = pet_breed;
    type = pet_type;
}
string Pet::getName() {
    return name;
}
```