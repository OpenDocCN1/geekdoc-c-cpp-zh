
![](img/bc8d48fdf2085fada03ec857f02d9145_467_0.png)

**FIGURE 14.25** Plot shown in a GUI Figure Window

The next example illustrates several features: radio buttons, grouping objects together (in this case in a button group), and the use of normalized units when setting the positions. The GUI presents the user with a choice of colors using two radio buttons, only one of which can be pressed at any given time. The GUI prints a string to the right of the radio buttons, in the chosen color.

The function uibuttongroup creates a mechanism for grouping together the buttons. Since only one button can be chosen at a time, there is a type of callback function called SelectionChangeFcn that is called when a button is chosen.

This function gets from the button group which button is chosen with the 'SelectedObject' property. It then chooses the color based on this. This property is initially set to the empty vector, so that neither button is selected; the default is that the first button would be selected.

The 'Units' property of the objects is set to 'Normalized', which means that rather than specifying in pixels the position, it is done as a percentage of the Figure Window. This allows the Figure Window to be resized.

```
guiWithButtongroup.m
function guiWithButtongroup
% guiWithButtongroup has a button group with 2 radio buttons
% Format: guiWithButtongroup

% Create the GUI but make it invisible for now while
% it is being initialized
f = figure('Visible', 'off', 'Color', 'white', 'Position', ...
    [360, 500, 400, 400]);

% Create a button group
group = uibuttongroup('Parent', f, 'Units', 'Normalized', ...
    'Position', [.2 .5 .4 .4], 'Title', 'Choose Color', ...
    'SelectionChangeFcn', @whatodo);

% Put two radio buttons in the group
toph = uicontrol(group, 'Style', 'radiobutton', ...
    'String', 'Blue', 'Units', 'Normalized', ...
    'Position', [.2 .7 .4 .2]);

both = uicontrol(group, 'Style', 'radiobutton', ...
    'String', 'Green', 'Units', 'Normalized', ...
    'Position', [.2 .4 .4 .2]);

% Put a static text box to the right
texth = uicontrol('Style', 'text', 'Units', 'Normalized', ...
    'Position', [.6 .5 .3 .3], 'String', 'Hello', ...
    'Visible', 'off', 'BackgroundColor', 'white');

set(group, 'SelectedObject', []) % No button selected yet

set(f, 'Name', 'GUI with button group')
movegui(f, 'center')
% Now the GUI is made visible
set(f, 'Visible', 'on')

function whatodo(source, eventdata)
% whatodo is called by the 'SelectionChangeFcn' property
% in the button group

which = get(group, 'SelectedObject');

if which == toph
    set(texth, 'ForegroundColor', 'blue')
else
    set(texth, 'ForegroundColor', 'green')
end

set(texth, 'Visible', 'on')

end
```

![](img/bc8d48fdf2085fada03ec857f02d9145_469_0.png)

![](img/bc8d48fdf2085fada03ec857f02d9145_469_1.png)

Figure 14.26 shows the initial configuration of the GUI: the button group is in place, as are the buttons (but neither is chosen).

Once a radio button has been chosen, the SelectionChangeFcn chooses the color for the string, which is printed in a static text box on the right as shown in Figure 14.27.

The uibuttongroup function is used specifically to group together buttons; other button groups can be grouped together similarly using the uipanel function.

## SUMMARY

## Common Pitfalls

- Confusing true color and colormap images.
- Forgetting that uicontrol object positions are within the Figure Window, not within the screen.

## Programming Style Guidelines

- Make a GUI invisible while it is being created, so that everything becomes visible at once.

## MATLAB Functions and Commands

| chirp | laughter | train |
|---|---|---|
| gong | splat | handel |

| sound | colormap | uibuttongroup |
|---|---|---|
| wavread | jet | uicontrol |
| wavrecord | image | movegui |
| wavwrite | imread | |
| wavplay | uipanel | |

## Exercises

- 1. Load two of the built-in MAT-file sound files (e.g., `gong` and `chirp`). Store the sound vectors in two separate variables. Determine how to concatenate these so that the sound function will play one immediately followed by the other; fill in the blank here: `sound( , 8192)`

- 2. The following function `playsound` plays one of the built-in sounds. The function has a cell array that stores the names. When the function is called, an integer is passed, which is an index into this cell array indicating the sound to be played. The default is 'train', so if the user passes an invalid index, the default is used. The appropriate MAT-file is loaded. If the user passes a second argument, it is the frequency at which the sound should be played (otherwise, the default frequency is used). The function prints what sound is about to be played and at what frequency, and then actually plays this sound. You are to fill in the rest of the following function. Here are examples of calling it (you can't hear it here, but the sound will be played!).

```
>> playsound(-4)
You are about to hear train at frequency 8192.0
>> playsound(2)
You are about to hear gong at frequency 8192.0
>> playsound(3, 8000)
You are about to hear laughter at frequency 8000.0
```

```
function playsound(caind, varargin)
%This function plays a sound

soundarray = { 'chirp', 'gong', 'laughter', 'splat', 'train' };
if caind < 1 || caind > length(soundarray)
    caind = length(soundarray);
end
mysound = soundarray{ caind };
eval(['load ' mysound])
% Fill in the rest
```

- 3. Write a script that will create the image shown in Figure 14.28 using a colormap.

![](img/bc8d48fdf2085fada03ec857f02d9145_471_0.png)

FIGURE 14.28 Image displaying four colors using a custom colormap

- 4. Write a script that will create the same image as in Exercise 3, using a 3D true color matrix.

- 5. Write a script that will generate a 50 x 50 image of pixels. The lower triangular part (including the diagonal) will be all white. The upper triangular part will be randomly either red or green for each element, as shown in Figure 14.29.

- 6. A script randcolors displays random colors in the Figure Window as shown in Figure 14.30. It starts with a variable nColors, which is the number of random colors to display (e.g., below this is 10). It then creates a colormap variable mycolormap, which has that many random colors, meaning that all three of the color components (red, green, and blue) are random real numbers in the range from 0 to 1. For example, if the output is not suppressed, the variable might store the following values:

```
>> randcolors
mycolormap =
   0.3804    0.0119    0.6892
   0.5678    0.3371    0.7482
   0.0759    0.1622    0.4505
   0.0540    0.7943    0.0838
   0.5308    0.3112    0.2290
   0.7792    0.5285    0.9133
   0.9340    0.1656    0.1524
   0.1299    0.6020    0.8258
   0.5688    0.2630    0.5383
   0.4694    0.6541    0.9961
```

The script then displays these colors in an image in the Figure Window.

![](img/bc8d48fdf2085fada03ec857f02d9145_472_0.png)

FIGURE 14.29 Triangular image of random red and green

![](img/bc8d48fdf2085fada03ec857f02d9145_472_1.png)

Note: Ignore the numbers on the y-axis in Figure 14.30 (they are defaults).

FIGURE 14.30 Rainbow of random colors

![](img/bc8d48fdf2085fada03ec857f02d9145_473_0.png)

![](img/bc8d48fdf2085fada03ec857f02d9145_473_1.png)

**FIGURE 14.31** Depiction of brightness perception

- 7. It is sometimes difficult for the human eye to perceive the brightness of an object correctly. For example, in Figure 14.31, the middle of both images is the same color, and yet, because of the surrounding colors, the one on the left looks lighter than the one on the right.

Write a script to generate a Figure Window similar to this one. Two 3 x 3 matrices were created. Using the default colormap, the middle elements in both were given a value of 12. For the image on the left, all other elements were given a value of 1, and for the image on the right, all other elements were given the value 32. Use subplot to display both images side by side (the axes shown here are the defaults).

![](img/bc8d48fdf2085fada03ec857f02d9145_473_2.png)

**FIGURE 14.32** Checkerboard

- 8. Write a script that will produce the output shown in Figure 14.32. Use eye and repmat to generate the required matrix efficiently. Also, use axis image to correct the aspect ratio.

In a random walk, every time a 'step' is taken, a direction is randomly chosen. Watching a random walk as it evolves, by viewing it as an image, can be very entertaining. However, there are actually very practical applications of random walks; they can be used to simulate diverse events such as the spread of a forest fire or the growth of a dendritic crystal.

- 9. The following function simulates a 'random walk,' using a matrix to store the random walk as it progresses. To begin with, all elements are initialized to 1. Then,
