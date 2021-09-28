## Attempt to pebblesearch for crAssphage in SRA

RefSeq: [`NC_024711.1`](https://www.ncbi.nlm.nih.gov/nuccore/NC_024711.1)

Running pebblesearch with this yields top hit [`SRR029696`](https://trace.ncbi.nlm.nih.gov/Traces/sra/?run=SRR029696) with score `466.74`.

Here is the genome coverage for `SRR029696` aligned against `NC_024711.1`:

```
> bedtools genomecov -ibam SRR029696.bam

Query_1	0	60102	97065	0.619193
Query_1	1	8588	97065	0.0884768
Query_1	2	7474	97065	0.0769999
...
```

61.9% of `NC_024711.1` is not covered by `SRR029696`. We would expect the top hit to have high coverage, therefore the pebblesearch index is insufficient for crAssphage.
