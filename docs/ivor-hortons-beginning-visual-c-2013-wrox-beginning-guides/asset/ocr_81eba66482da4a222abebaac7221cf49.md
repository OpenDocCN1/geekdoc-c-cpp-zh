```
const double rollWidth (21.0); // Standard roll width
const double rollLength (12.0*33.0); // Standard roll length(33ft.)
int strips_per_roll {}; // Number of strips in a roll
int strips_reqd {}; // Number of strips needed
int nrolls {}; // Total number of rolls
cout << endl; // Start a new line
<< "Enter the height of the room in inches: ";
cin >> height;
cout << endl; // Start a new line
<< "Now enter the length and width in inches: ",
cin >> length >> width;
strips_per_roll = rollLength / height; // Get number of strips per roll
perimeter = 2.0*(length + width); // Calculate room perimeter
strips_reqd = perimeter / rollWidth; // Get total strips required
nrolls = strips_reqd / strips_per_roll; // Calculate number of rolls
cout << endl
<< "For your room you need " << nrolls << " rolls of wallpaper."
<< endl;
return 0;
}
```

Unless you are more adept than I am at typing, chances are there will be a few errors when you compile this for the first time. Once you have fixed the typos, it will compile and run just fine. You'll get a couple of warning messages from the compiler. Don't worry about them — the compiler is just making sure you understand what's going on. I'll explain the reason for the warnings.

# How It Works

One thing needs to be clear at the outset — I assume no responsibility if you run out of wallpaper as a result of using this program! As you'll see, all errors in the estimate of the number of rolls required are due to the way C++ works and to the wastage that inevitably occurs when you hang your own wallpaper — usually 50 percent plus!

I'll work through the statements in sequence, picking out the interesting, novel, or even exciting features. The statements down to the start of the body of main() are familiar territory by now, so I will take those for granted.

A couple of general points about the layout of the code are worth noting. First, the statements in main() are indented to make the extent of the body easier to see, and second, sets of statements are separated by a blank line to indicate that they are functional groups. Indenting statements is a fundamental technique in laying out C++ code. You will see that this is applied universally to provide visual cues to the logical blocks in a program.