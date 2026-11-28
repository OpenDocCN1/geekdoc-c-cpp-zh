```
```python
print("2. Binary Search (Requires sorted data)")
search_choice = input("Choose a searching algorithm (1/2): ")
target = int(input("Enter the number to search: "))
if search_choice == '1':
    result = linear_search(data, target)
    if result != -1:
        print(f"Element found at index {result}")
    else:
        print("Element not found
```
```