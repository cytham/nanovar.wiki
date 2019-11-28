## NanoVar output files
| Output file suffix | File type | Description |
| :--- | :--- | :--- |
| .total.nanovar.vcf  | VCF file | Total SV output produced as a result of clustered_novel adjacencies_observed in long read alignments (Contains high false positive SVs). |
| .pass.nanovar.vcf   | VCF file | A high confident subset of SVs from the total.vcf file which were filtered by the score threshold (Enriched for true SVs). |
| .pass.nanovar.report.html | HTML report  | A summary report for convenient viewing of the run overview and statistics of results. |
| svread-overlap.tsv | overlap file | A tab-delimited file that associates SV "leader" reads to its overlapping "supporting" reads for each SV (See below). |

### VCF files
Each line in the VCF file body represents a novel adjacency. Below are descriptions of each column.

| Column # | Name | Description | 
| :--- | :--- | :--- |
| 1 | CHROM | Chromosome name of the left breakend of the novel adjacency. |
| 2 | POS | Coordinate of the left breakend of the novel adjacency. |
| 3 | ID | Assigned SV identification code, where the last 5 characters (e.g. ABC12) can be used to search for its supporting reads in the overlap file. |
| 4 | REF | Not in used (Default as N). |
| 5 | ALT | SV type: Deletion (DEL), Insertion (INS), Tandem duplication (DUP), Inversion (INV), or shows a breakend record for breakends (BND). |
| 6 | QUAL | SV score |
| 7 | FILTER | Indicated as "PASS" if SV score is above or equal to score threshold. Indicated as "FAIL" otherwise. |
| 8 | INFO | Contains various information about the novel adjacency, see table below. |
| 9 | FORMAT | Order of genotype fields. GT - genotype, DP - total read depth of region, AD - read depth for each allele |
| 10 | $SAMPLE | Genotype information presented in the order specified in FORMAT |

#### Column 8 INFO description
| Column # | Name | Description |
| :--- | :--- | :--- |
| 1 | SVTYPE | SV type classification. |
| 2 | END | Coordinate of the right breakend of the novel adjacency. |
| 3 | SVLEN | Approximated length of SV in base pairs. |
| 4 | SR | Number of supporting reads covering the novel adjacency. |
| 5 | NN | Neural network probability score before Phred conversion to QUAL confidence scores.|
| 6 | SV2 | Only for BND SV type. It indicates a translocation (TLO) or transposition (TPO) event. |

_Note that columns are separated by semi-colons ";"._

### HTML report
Please visit the NanoVar report page [here](https://github.com/cytham/nanovar/wiki/NanoVar-report).

### SV-read overlap file
This file allows you to search for the names of all the long reads which support a particular SV. Get the unique ID of its SV
 ID (last five characters) from column 3 of VCF file and search it in the overlap file to find all reads which supports the SV
 . The unique ID belongs to the "Leader" read which is connected to its "Supporting" reads when searched in the overlap
  file. See example below. 

| Column 1 (Leader read) | Column 2 (Comma-seperated supporting reads) |
| :--- | :--- |
| unique_id1\~read_name1 | read_name2\~unique_id2,read_name3\~unique_id3 |
| e.g. 1QDYU\~ReadA | e.g. ReadB\~R3IXZ,ReadC\~GK0BL |

In column 1, "1QDYU\~ReadA" is the ID of a "Leader" read with read name "ReadA". Its
 adjacent column (column 2) shows the names of the "Supporting" reads ("ReadB" and "ReadC"). 
 
 In order to search for all supporting reads of a
  SV, you can search the unique ID in the file using regular expression (e.g. `grep "1QDYU" svread-overlap.tsv`).