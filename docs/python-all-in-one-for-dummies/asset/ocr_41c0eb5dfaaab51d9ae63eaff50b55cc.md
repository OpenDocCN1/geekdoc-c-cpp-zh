# Having Fun with Multi-Key Dictionaries

So far, you've worked with a dictionary that has one value (a person's name) for each key (an abbreviation of that person's name). But it's not unusual for a dictionary to have multiple key:value pairs for one item of data.

For example, suppose that just knowing the person's full name isn't enough. You want to also know the year the person was hired, the person's date of birth, and whether that employee has been issued a company laptop. The dictionary for any one person might look like this:

```
employee = {
    'name': 'Haru Tanaka',
    'year_hired': 2005,
    'dob': '11/23/1987',
    'has_laptop': False
}
```

Or suppose you need a dictionary of products that you sell. For each product, you want to know its name, its unit price, whether it's taxable, and how many you currently have in stock. The dictionary might look something like this (for one product):

```
product = {
    'name': 'Ray-Ban Wayfarer Sunglasses',
    'unit_price': 112.99,
    'taxable': True,
    'in_stock': 10
}
```

Note that in each example, the key name is in quotation marks. We used single quotes in the sample code, but you can use either single or double quotes. We even enclosed the date in dob (date of birth) in quotation marks. If you don't, it may be treated as a set of numbers, as in '11 divided by 23 divided by 1987' which isn't useful information. Booleans are either True or False (initial caps) with no quotation marks, either. Integers (2005, 10) and floats (112.99) are not enclosed in quotation marks, either.

Remember that the value for a property can be a list, tuple, or set; it doesn't have to be a single value. For example, for the sunglasses product, maybe you offer two models, black and tortoise. You could add colors or model key and list the items as a comma-separated list in square brackets, like this:

```
product = {
    'name': 'Ray-Ban Wayfarer Sunglasses',
```