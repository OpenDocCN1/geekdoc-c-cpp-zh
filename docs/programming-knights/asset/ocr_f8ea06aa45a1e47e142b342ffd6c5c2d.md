In this example, we'll simulate people checking into a hotel. Each person checking in will get assigned the first available room. A good exercise would be to add a checkout function to this example.

In this example, we'll use an array to store the rooms. A 1 will indicate that the room is available to use and a 0 will indicate that it is full. (One could easily switch this convention, if they wanted.) In addition, we'll keep one variable that stores how many rooms are currently available in the hotel struct. Note that a program could use more than one hotel variable, but this program only uses one.

# Hotel Example

Here is the program:

```
#include <stdio.h>

#define SIZE 10

struct hotel {
	int rooms[SIZE];
	int available;
};

void init_hotel(struct hotel *h);
void get_room(struct hotel *h);
int find_room(struct hotel *h);

int main() {
	struct hotel plaza;
	int ans;
	init_hotel(&plaza);

	printf("Would you like to check out a room?(y=1,n=0)\\n");
	scanf("%d", &ans);

	while (ans == 1) {
		get_room(&plaza);
		printf("Would you like to check out a room?(y=1,n=0)\\n");
		scanf("%d", &ans);
	}

	return 0;
},
void init_hotel(struct hotel *h) {
```