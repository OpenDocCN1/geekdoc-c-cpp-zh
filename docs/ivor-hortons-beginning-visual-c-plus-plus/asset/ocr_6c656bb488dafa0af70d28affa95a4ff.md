```
gcnew array<String^>{"Louise", "Jack*", // Grade A
gcnew array<String^>{"Bill", "Mary", "Ben", "Joan"}, // Grade B
gcnew array<String^>{"Jill", "Will", "Phil"}, // Grade C
gcnew array<String^>{"Ned", "Fred", "Ted", "Jed", "Ed"}, // Grade D
gcnew array<String^>{"Dan", "Ann"} // Grade E
});

wchar_t gradeLetter('A');

for each(array< String^ >^ grade in grades)
{
    Console::WriteLine(L"Students with Grade {0}.", gradeLetter++);

    for each (String^ student in grade)
        Console::Write(L"{0,12}", student); // Output the current name

    Console::WriteLine(); // Write a newline
}

return 0;
)
```

This example produces the following output:

```
Students with Grade A:
Louise Jack

Students with Grade B:
Bill Mary Ben Joan

Students with Grade C:
Jill Phil

Students with Grade D:
Will Phil

Students with Grade E:
Ned Fred Ted Jed Ed

Students with Grade E:
Dan Ann
```

# How It Works

The array definition is exactly as you saw in the previous section. Next, you define the gradeLetter variable as type wchar_t with the initial value 'A'. This is to be used to present the grade classification in the output.

The students and their grades are listed by the nested loops. The outer for each loop iterates over the elements in the grades array:

```
for each(array< String^ >^ grade in grades)
{
    // Process students in the current grade...
}
```

The loop variable grade is of type array< String^ >^ because that's the element type in the grades array. The variable grade references each of the arrays of String^ handles in turn: the first time around