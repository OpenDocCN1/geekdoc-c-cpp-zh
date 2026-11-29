```
<title>The Ambassador in China (Stuart) to the
Secretary of State</title>
<body>539. Col. Dau returned from Taipei (Embtel
500, Mar. 9) Mar. 11 and his view situation
telegraphed War Department with request
information be transmitted to State
Department.</body>
</document>
</documents>
```

```
let $query-term := "Taipei"
for $document score $score in $documents/document
[
    title contains text (($query-term) weight (10))
    or
    body contains text (($query-term))
]
order by $score descending
return <hit score="{ fn:format-number($score, '0.00') }">
{ $document/title }</hit>
```

The results are as follows:

```
<hit score="0.79">
<title>The Secretary of State to the Consul at Taipei
(Edgar)</title>
</hit>
<hit score="0.03">
<title>The Ambassador in China (Stuart) to the
Secretary of State</title>
</hit>
```

Without the additional weighting, the first article will only have a score
of 0.08, which still gives it an edge over the second. But the additional
weight given to the title would certainly rocket the first article to the top of
a large set of documents on this topic.