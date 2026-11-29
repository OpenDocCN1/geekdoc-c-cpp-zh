```
```
...
int db_find(char *id, unsigned int mnemonic_id,
            struct db_rec **rec);
...
void process_run(struct gfh_task **tasks, int task_count);
...
```
```

Now imagine that we can put all of the declarations in one file and surround them with a class declaration:

```
```
class program
{
public:
    int db_find(char *id, unsigned int mnemonic_id,
                struct db_rec **rec);
    ...
    void process_run(struct gfh_task **tasks, int task_count);
    ...
};
```
```

Now we can find each function definition (here's one):

```
```
int db_find(char
            *id,
            unsigned int
            mnemonic_id,
            struct db_rec
            **rec);
{
    ...
}
```
```

And prefix its name with the name of the class:

```
```
int program::db_find(char
                     *id,
                     unsigned int
                     mnemonic_id,
                     struct db_rec
                     **rec);
{
    ...
}
```
```

Now we have to write a new main() function for the program:

```
```
int main(int ac, char **av)
{
program the_program;
}
return the_program.main(ac, av);
}
```
```