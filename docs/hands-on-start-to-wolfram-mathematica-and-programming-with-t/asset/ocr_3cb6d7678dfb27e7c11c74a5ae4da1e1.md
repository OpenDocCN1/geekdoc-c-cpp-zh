Other scientific datasets include **ProteinData**, which provides information for over 27,000 proteins, including their associated molecule plots and biological processes.

```
ProteinData["SERPINA3", "MoleculePlot"]
```

![](bbox=[0.25, 0.222, 0.458, 0.422])

```
ProteinData["SERPINA3", "BiologicalProcesses"]
```

```
{AcutePhaseResponse, InflammatoryResponse, RegulationOfLipidMetabolicProcess}
```

**GenomeData** includes data on the human genome, from gene sequencing and location properties to functional properties. **GenomeLookup** in particular leverages Mathematica's efficient pattern-matching capabilities by using string patterns to find corresponding chromosomes where given strings occur.

```
GenomeData["ZXDB", "ProteinNames"]
```

```
{zinc finger, X-linked, duplicated B}
```

```
GenomeLookup["GATTACAGATTACAGATTA"]
```

```
{{{Chromosome,2, 1}, {87696557, 87696575}},
{{Chromosome,2, -1}, {131142192, 131142210}},
{{Chromosome,4, -1}, {178364156, 178364174}}}
```