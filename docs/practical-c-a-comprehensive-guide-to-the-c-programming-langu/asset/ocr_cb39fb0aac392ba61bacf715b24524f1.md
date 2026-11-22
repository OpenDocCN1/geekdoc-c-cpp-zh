```
for (int i = 0; i < num_records; i++) {
    fwrite(&recs[i], sizeof(struct record), 1, file);
}

// Close the file
fclose(file);

printf("Database has been created and populated.\n");

return 0;
}
```

We want to implement a function that, given an ID, retrieves the corresponding record without reading the entire file.
Here is how we might use `fseek` to accomplish this:

C:

```
#include <stdio.h>

// Structure for a record
struct record {
    int id;
    char name[20];
    char address[30];
    char phone[20];
    char email[30];
};

// Function to retrieve a record by its id
struct record get_record_by_id(int id, FILE *file) {
    struct record rec;
```