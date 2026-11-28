# Program 12-8 (continued)

```
20\tchar lookUp[S_LENGTH]; // For user input\n21\tchar *strPtr = NULL; // Result from strstr\n22\n23\t// Get user input\n24\tcout << "\\tProduct Database\\n\\n";\n25\tcout << "Enter a product number to search for: ";\n26\tcin.getline(lookUp, S_LENGTH);\n27\n28\t// Search for the string\n29\tint index = 0;\n30\twhile(index < N_ITEMS)\n31\t{\n32\t\tstrPtr = strstr(prods[index], lookUp);\n33\t\tif (strPtr != NULL)\n34\t\t\tbreak;\n35\t\tindex++;\n36\t}\n37\n38\t// Output the result of the search\n39\tif (strPtr == NULL)\n40\t\tcout << "No matching product was found.\\n";\n41\telse\n42\t\tcout << prods[index] << endl;\n43\n44\treturn 0;\n45}
```

# Program Output with Example Input Shown in Bold

Product Database\n\nEnter a product to search for: CD257[Enter]\nCD257 CD Player

# Program Output with Other Example Input Shown in Bold

Product Database\n\nEnter a product to search for: CS[Enter]\nCS109 Car Stereo

# Program Output with Other Example Input Shown in Bold

Product Database\n\nEnter a product to search for: AB[Enter]\nNo matching product was found.

In Program 12–8, the loop in lines 29–36 cycles through each C-string in the array calling the following statement:

```
strPtr = strstr(prods[index], lookUp);
```

The strstr function searches the string referenced by prods[index] for the name entered by the user, which is stored in lookUp. If lookUp is found inside prods[index], the