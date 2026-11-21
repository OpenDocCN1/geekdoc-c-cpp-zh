```
application.m

% This script explores e and the exponential function
% Call a function to display a menu and get a choice
choice = eoption;
% Choice 4 is to exit the program
while choice ~= 4
    switch choice
        case 1
            % Explain e
            explain;
        case 2
            % Approximate e using a limit
            limit;
        case 3
            % Approximate exp(x) and compare to exp
            x = input('Please enter a value for x:');
            expfn(x);
    end
    % Display menu again and get user's choice
    choice = eoption;
end
```

```
eoption.m

function choice = eoption
% eoption prints the menu of options and error-checks
% until the user pushes one of the buttons
% Format: eoption or eoption()
choice = menu('Choose an e option', 'Explanation', ...
    'Limit', 'Exponential Function', 'Exit Program');
% If the user closes the menu box rather than
% pushing one of the buttons, choice will be 0
while choice == 0
    disp('Error-please choose one of the options.')
    choice = menu('Choose an e option', 'Explanation', ...
        'Limit', 'Exponential function', 'Exit Program');
end
end
```

```
explain.m

function explain
% explain explains a little bit about e
% Format: explain or explain()
fprintf('The constant e is called the natural')
fprintf('exponential base.\n')
fprintf('It is used extensively in mathematics and')
fprintf('engineering.\n')
fprintf('The value of the constant e is ~ 2.7183\n')
fprintf('Raising e to the power of x is so common that')
fprintf('this is called the exponential function.\n')
fprintf('An approximation for e is found using a limit.\n')
fprintf('An approximation for the exponential function')
fprintf('can be found using a series.\n')
end
```