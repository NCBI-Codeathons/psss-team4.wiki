## Inputs

(we probably won't use all of these)
- Sars2: NC_045512.2 (https://www.ncbi.nlm.nih.gov/nuccore/NC_045512.2)
- Crassphage: NC_024711.1 (* see post-conference note added below)
- Bacteriophage T4: NC_000866.4 (https://www.ncbi.nlm.nih.gov/nuccore/29366675?sat=50&satkey=26787819)
- E. coli: NC_000913.3 (https://www.ncbi.nlm.nih.gov/nuccore/556503834?sat=50&satkey=48187781)
- Ebola: NC_002549.1 (https://www.ncbi.nlm.nih.gov/nuccore/NC_002549.1)
- Klebsiella phage K11 NC_011043.1 (https://www.ncbi.nlm.nih.gov/nuccore/194100415?sat=50&satkey=26790357)
- Acidianus filamentous virus 1 NC_005830.1 (https://www.ncbi.nlm.nih.gov/nuccore/45655866?sat=51&satkey=72306780)
- ancient caribou feces virus NC_024907.1 (https://www.ncbi.nlm.nih.gov/nuccore/NC_024907.1)

## Software Versions

- BLAST+ version: 2.12.0
- ElasticBLAST version: 0.1.9

## Workflow

For each input sequence:

1. Run pebblesearch
2. Filter SRA run accessions based on some criteria
3. Build a BLAST target database representing the filtered SRA dataset
4. Run Elastic-BLAST on that dataset

## Post-conference note

The Crassphage NC_024711.1 record has since been suppressed, triggered by the underlying GenBank record JQ995537.1 also having been suppressed (citing the [reason](https://www.ncbi.nlm.nih.gov/nuccore/JQ995537.1?report=girevhist) that the sequence was not directly determined by the submitter)
- you may always access the now-obsolete version that was used during the codeathon at https://www.ncbi.nlm.nih.gov/nuccore/674660337?sat=4&satkey=442070868
- there is also a replacement record approved by the ICTV for the same species, Carjivirus communis, found at https://www.ncbi.nlm.nih.gov/nuccore/NC_067194.1 (with almost 100% nucleotide sequence identity)
