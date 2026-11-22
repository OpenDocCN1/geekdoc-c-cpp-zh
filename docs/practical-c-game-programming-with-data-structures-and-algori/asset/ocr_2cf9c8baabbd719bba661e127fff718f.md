![](bbox=[0.22, 0.09, 0.78, 0.31])

Figure 2.9 - Store hero team characters as an array

The following code snippet demonstrates a possible implementation using Knight:

```
PlayerEntity PlayerHeroes[MAX_NUM_CARDS];
EnemyEntity Enemies[MAX_NUM_ENEMIES];
```

Now we can assign each element of the PlayerEntity array to each player hero position:

```
#define LEFT_MOST_HERO 0
#define MID_LEFT_HERO 1
#define CENTER_HERO 2
#define MID_RIGHT_HERO 3
#define RIGHT_MOST_HERO 4
```

We can access the PlayerEntity in the center position by simply using the index:

```
PlayerHeroes[CENTER_HERO].Actor->Scale = Vector3{ 3.0f, 5.0f, 3.0f };
```

The array's rapid index-based access makes it ideal for applications requiring quick random data access.

# Enumerating elements in the array

Since elements in the array can be easily accessed through an index, we need to enumerate all indices with a loop to traverse the entire array in any direction we want. The following code snippet enumerates all EnemyEntity in the array:

```
for(int i=0;i< MAX_NUM_ENEMIES; i++)
enemies[i].DoSomething();
```