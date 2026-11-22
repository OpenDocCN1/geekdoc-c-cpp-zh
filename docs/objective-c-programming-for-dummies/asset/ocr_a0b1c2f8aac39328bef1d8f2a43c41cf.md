Although this example may seem overly simple, it generally illustrates what programming is all about. When you write a program in Objective-C, all you are doing is providing a set of instructions for the computer to follow. The preceding example is not perfect, but actually it is much closer to illustrating how Objective-C programming works than you might think. So, considering the peanut butter and jelly sandwich example, here is how you get your lunch made (if you are lucky enough to have a chef):

+   1. Give the chef the recipe.
+   2. He or she gets the ingredients together and then follows the instructions on what to do with the ingredients.

Voilà, you have a peanut butter and jelly sandwich.

Figure 1-1 shows how a computer program works, using the peanut butter and jelly sandwich example.

```
int main(int argc, char*argv[]) {
char* theSandwich = "I hate peanut butter and jelly";
printf (theSandwich);
return 0;
}
```

![](bbox=[0.32, 0.57, 0.78, 0.98])

**Figure 1-1:** The peanut butter and jelly program outputs data.