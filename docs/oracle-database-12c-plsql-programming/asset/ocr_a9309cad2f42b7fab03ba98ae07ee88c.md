# SETTING UP YOUR ENVIRONMENT

```
44 dbms_output.put_line( chr(9) );
45
46 insert into run_stats
47 select 'after 2', stats.* from stats;
48
49 dbms_output.put_line
50 ( rpad( 'Name', 30 ) || lpad( 'Run1', 16 ) ||
51 lpad( 'Run2', 16 ) || lpad( 'Diff', 16 ) );
52
53 for x in
54 ( select rpad( a.name, 30 ) ||
55 to_char( b.value-a.value, '999,999,999,999' ) ||
56 to_char( c.value-b.value, '999,999,999' ) ||
57 to_char( ( ( c.value-b.value)-(b.value-a.value) ),
58 '999,999,999' ) data
59 from run_stats a, run_stats b, run_stats c
60 where a.name = b.name
61 and b.name = c.name
62 and a.runid = 'before'
63 and b.runid = 'after 1'
64 and c.runid = 'after 2'
65 and c.runid = 'after 2'
66 and abs( ( c.value-b.value) - (b.value-a.value) )
67 > p_difference_threshold
68 order by abs( ( c.value-b.value)-(b.value-a.value))
69 ) loop
70 dbms_output.put_line( x.data );
71 end loop;
72
73 dbms_output.put_line( chr(9) );
74 dbms_output.put_line
75 ( 'Run1 latches total versus runs -- difference and pct' );
76 dbms_output.put_line
77 ( lpad( 'Run1', 14 ) || lpad( 'Run2', 19 ) ||
78 lpad( 'Diff', 18 ) || lpad( 'Pct', 11 ) );
79
80 for x in
81 ( select to_char( run1, '9,999,999,999,999' ) ||
82 to_char( run2, '9,999,999,999,999' ) ||
83 to_char( round( 100*decode( run2, 0, to_number(0), run2) *100,2 ), '99,999.99' ) || '%' data
84 from ( select sum(b.value-a.value) run1, sum(c.value-b.value) run2,
85 sum( ( c.value-b.value)-(b.value-a.value)) diff
86 from stats a, run_stats b, run_stats c
87 where a.name = b.name
88 and b.name = c.name
89 and a.runid = 'before'
90 and b.runid = 'after 1'
91 and c.runid = 'after 2'
92 and a.name like 'LATCH%'
93 )
94 ) loop
xl
```