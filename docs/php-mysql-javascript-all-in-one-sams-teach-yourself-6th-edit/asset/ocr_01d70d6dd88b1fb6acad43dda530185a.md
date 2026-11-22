# Inserting Records into the store_items Table

The following queries add three item records to each category. Feel free to add many more.

```
INSERT INTO store_items VALUES (1, 1, 'Baseball Hat', 12.00,
'Fancy, low-profile baseball hat.', 'baseballhat.gif');

INSERT INTO store_items VALUES (2, 1, 'Cowboy Hat', 52.00,
'10 gallon variety', 'cowboyhat.gif');

INSERT INTO store_items VALUES (3, 1, 'Top Hat', 102.00,
'Good for costumes.', 'tophat.gif');

INSERT INTO store_items VALUES (4, 2, 'Short-Sleeved T-Shirt',
12.00, '100% cotton, pre-shrunk.', 'tshirt.gif');

INSERT INTO store_items VALUES (5, 2, 'Long-Sleeved T-Shirt',
15.00, 'Just like the short-sleeved shirt, with longer sleeves.',
'lstshirt.gif');

INSERT INTO store_items VALUES (6, 2, 'Sweatshirt', 22.00,
'Heavy and warm.', 'sweatshirt.gif');

INSERT INTO store_items VALUES (7, 3, 'Jane’s Self-Help Book',
12.00, 'Jane gives advice.', 'selfhelpbook.gif');

INSERT INTO store_items VALUES (8, 3, 'Generic Academic Book',
35.00, 'Some required reading for school, will put you to sleep.',
'boringbook.gif');

INSERT INTO store_items VALUES (9, 3, 'Chicago Manual of Style',
9.99, 'Good for copywriters.', 'chicagostyle.gif');
```

# NOTE

The preceding queries refer to various graphics which are not included in the code. You can find free-to-use images online or make some placeholder graphics of your own.

# Inserting Records into the store_item_size Table

The following queries associate sizes with one of the three items in the shirts category and a generic “one size fits all” size to each of the hats (assume that they’re strange hats). On your own, insert the same set of size associations for the remaining items in the shirts category:

```
INSERT INTO store_item_size (item_id, item_size) VALUES (1,'One Size Fits All');
INSERT INTO store_item_size (item_id, item_size) VALUES (2,'One Size Fits All');
INSERT INTO store_item_size (item_id, item_size) VALUES (3,'One Size Fits All');
```