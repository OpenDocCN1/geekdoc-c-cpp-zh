```
18
19 -- Define cursor.
20 CURSOR c IS
21 SELECT keyword
22 , reserved
23 , res_type
24 , res_attr
25 , res_semi
26 FROM v$reserved_words
27 ORDER BY keyword;
28
29 FUNCTION format_list (pv_list_in LIST) RETURN BOOLEAN IS
30 -- Declare control variables.
31 lv_counter NUMBER := 1;
32 lv_current VARCHAR2(1);
33 lv_element CLOB;
34 lv_status BOOLEAN := TRUE;
35 BEGIN
36 -- Read through an alphabetically indexed collection.
37 WHILE (lv_counter < pv_list_in.COUNT) LOOP
38 IF lv_counter = 1 THEN
39 lv_current := pv_list_in.FIRST;
40 lv_element := pv_list_in(lv_current);
41 ELSE
42 IF pv_list_in.NEXT(lv_current) IS NOT NULL THEN
43 lv_current := pv_list_in.NEXT(lv_current);
44 lv_element := pv_list_in(lv_current);
45 END IF;
46 END IF;
47 lv_counter := lv_counter + 1;
48 dbms_output.put_line('['||lv_current||'] ['||lv_element||']');
49 END LOOP;
50 RETURN lv_status;
51 END format_list;
52
53 BEGIN
54 -- Initialize reserved word and keyword collections.
55 FOR i IN 1 .. lv_code.LAST LOOP
56 FOR j IN 1 .. lv_code(i).COUNT LOOP
57 IF lv_code(i) = UPPER(SUBSTR(j.keyword,1,1)) THEN
58 IF NOT lv_reserved_word.EXISTS(lv_code(i)) THEN
59 lv_reserved_word(lv_code(i)) := j.keyword;
60 ELSE
61 lv_reserved_word(lv_code(i)) :=
62 lv_reserved_word(lv_code(i)) || ' , ' || j.keyword;
63 END IF;
64 END IF;
65 END LOOP;
66 END LOOP;
67 END LOOP;
```