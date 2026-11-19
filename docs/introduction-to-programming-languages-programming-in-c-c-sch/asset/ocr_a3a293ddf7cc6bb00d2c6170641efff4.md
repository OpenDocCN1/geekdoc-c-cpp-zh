```
// Case 2: The structure still has unfilled slots.
else {
    newPerson = (struct person*) malloc(sizeof(struct person));
    if (newPerson == NULL) {
        fprintf("Fatal Error: Out of Memory. Exiting now.");
        return 0;
    }
    else {
        printf("Enter the name:\n");
        scanf("%s", newPerson->name);
        printf("Enter the phone number:\n");
        scanf("%d", &newPerson->phone, sizeof(newPerson->phone));
        printf("Enter the e-mail:\n");
        scanf("%s", newPerson->email);
        do {
            printf("Enter the degree: select 0 for diploma, select 1
for bachelor, select 2 for master, or select 3 for doctor:\n");
            scanf("%d", &newPerson->degree);
        } while (newPerson->degree < diploma || newPerson->degree >
doctor) {
            printf("Please enter a value from 0 to 3.\n");
        }
    } while (newPerson->degree < diploma || newPerson->degree >
doctor);
    newNode->plink = newPerson;
    if (*ptrToHead == NULL) {
        *ptrToHead = newNode;
        (*ptrToHead)->next = NULL;
        return 0;
    }
    else if {
        if (strcmp(newPerson->name, (*ptrToHead)->plink->name) < 0) {
            newNode->next = *ptrToHead;
            *ptrToHead = newNode;
            return 0;
        }
        iterator = *ptrToHead;
        follower = iterator;
        while (iterator != NULL) {
            if (strcmp(newPerson->name, iterator->plink->name) < 0) {
                newNode->next = iterator;
                follower->next = newNode;
                return 0;
            }
        }
    }
}
```