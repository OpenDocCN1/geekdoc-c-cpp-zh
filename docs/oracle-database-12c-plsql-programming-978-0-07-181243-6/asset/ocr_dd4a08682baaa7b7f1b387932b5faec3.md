```
9      WHERE REGEXP_LIKE(
10     story_thread,'a last alliance of elves and men','i');
11     BEGIN
12     OPEN c;
13     LOOP
14     FETCH c INTO lv_container;
15     EXIT WHEN c%NOTFOUND;
16     -- Count the number of instances of Sauron in the string.
17     lv_end := REGEXP_COUNT(lv_container,'Sauron',lv_begin,'i');
18
19     -- Replace all instances one at a time.
20     FOR i IN 1..lv_end LOOP
21     lv_container := REGEXP_REPLACE(
22     lv_container,'Sauron','Sauron',lv_begin,1,'i');
23     END LOOP;
24     dbms_output.put_line(lv_container);
25     END LOOP;
26     END;
27     /
```

It prints the modified string:

![](bbox=[0.105, 0.453, 0.155, 0.472])

"The prologe, spoken by Galadriel, shows the Dark Lord Sauron forging the One Ring, which he can use to conquer the lands of Middle-earth through his enslavement of the bearers of the Rings of Power. The Rings of Power are powerful magical rings given to individuals from the races of Elves, Dwarves, and Men. A Last Alliance of Elves and Men is formed to counter Sauron and his forces at the foot of Mount Doom, but Sauron himself appears to kill Elendil, the king of the Mannish kingdom of Gondor. Just afterward, Isildur grabs his father's broken sword Narsil and slashes at Sauron's hand. The stroke cuts off Sauron's fingers, separating him from the Ring and vanquishing his army. However, because Sauron's life is bound in the Ring, he is not completely defeated until the Ring itself is destroyed. Isildur takes the Ring and succumbs to its temptation, refusing to destroy it, but he is later ambushed and killed by orcs and the Ring is lost in the river into which Isildur fell."

A call to the REGEXP_LIKE function in the cursor looks for the correct row in the table. The call to the REGEXP_COUNT function on line 17 counts the number of times Sauron appears in the string. It does that by starting at the beginning of the lv_container string and looking through it for all instances of the literal word—Sauron. While not done in this case, the combination of subexpressions and nested subexpressions would let you check for alternatives.

The call to REGEXP_REPLACE on lines 21 and 22 replaces all occurrences of Sauron with Sauron by reading the entire string each time through the loop and replacing the first instance of Sauron. After replacing the first occurrence, it returns the modified string to a new copy of the variable. The loop then performs the same operation until all instances are replaced.

# REGEXP_SUBSTR Function

The REGEXP_SUBSTR function was enhanced in Oracle Database 11g to enable the use of a restricting subordinate expression, and it retains the same capabilities in Oracle Database 12c. The REGEXP_SUBSTR function lets you find a substring inside a string.