Note that the strings ‘Cheese’, ‘Shroom’, and ‘Sausage’ are just labels on the buttons. The actual value of the button push in this example would be 1, 2, or 3.

A script that uses this menu function would then use either an if-else statement or a switch statement to take an appropriate action based on the button pushed. For example, the following script simply prints which pizza to order, using a switch statement.

```
pickpizza.m
%This script asks the user for a type of pizza
% and prints which type to order using a switch
mypick = menu('Pick a pizza','Cheese','Shroom','Sausage');
switch mypick
    case 1
        disp('Order a cheese pizza')
    case 2
        disp('Order a mushroom pizza')
    case 3
        disp('Order a sausage pizza')
    otherwise
        disp('No pizza for us today')
end
```

This is an example of running this script and clicking on the “Sausage” button:

```
>> pickpizza
Order a sausage pizza
```

# QUICK QUESTION!

How could the otherwise action get executed in this switch statement? Answer: If the user clicks on the red “X” on the top right of the menu box instead of on one of the three buttons, the value returned from the menu function will be 0, which will cause the otherwise clause to be executed. This could also have been accomplished using a case 0 label instead of otherwise

Instead of using a switch statement in this script, an alternative method would be to use an if-else statement with elseif clauses.

```
pickpizzaelseif.m
%This script asks the user for a type of pizza
% and prints which type to order using if-else
mypick = menu('Pick a pizza','Cheese','Shroom','Sausage');
if mypick == 1
    disp('Order a cheese pizza')
```