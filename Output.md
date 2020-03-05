## NanoVar output files
| Output file suffix | File type | Description |
| :--- | :--- | :--- |
| .nanovar.total.vcf  | VCF file | Total SV output produced as a result of clustered _novel adjacencies_ observed in long read alignments (May contain high false positive SVs). |
| .nanovar.pass.vcf   | VCF file | A high confident subset of SVs from the total.vcf file which were filtered by the score threshold (Basically enriched for true SVs). |
| .nanovar.pass.report.html | HTML report  | A summary report for convenient viewing of run overview and statistics of results ([See below](#html-report)). |
| sv_support_reads.tsv | TSV file | A tab-delimited file that associates "SV-ID" for each SV to its supporting reads ([See below](#identifying-the-supporting-reads-of-an-sv)). |

### VCF files
Each line in the VCF file body represents a novel adjacency. Below are descriptions of each column.

| Column # | Name | Description | 
| :--- | :--- | :--- |
| 1 | CHROM | Chromosome name of the left breakend of the novel adjacency. |
| 2 | POS | Coordinate of the left breakend of the novel adjacency. |
| 3 | ID | Assigned SV identification code which can be used to search for its supporting reads in the sv_support_reads.tsv. |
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
| 2 | END | Coordinate of the right breakend of the novel adjacency. Will be POS+1 for BND SVs. |
| 3 | SVLEN | Approximated length of the SV in base pairs. |
| 4 | SR | Number of supporting reads covering the novel adjacency. |
| 5 | NN | Neural network probability score before Phred conversion to QUAL confidence scores.|
| 6 | SV2 | Used only for BND SV type. It indicates a translocation (TLO) or transposition (TPO) event. |

_Note that columns are separated by semi-colons ";"._

### HTML report
Please visit the NanoVar report page [here](https://github.com/cytham/nanovar/wiki/NanoVar-report).

### Identifying the supporting reads of an SV
The sv_support_reads.tsv file allows you to search for the read names of all the long reads which support a particular SV. Obtain the SV's unique SV-ID from column 3 of the VCF file and search it in the this file to find all reads which supports the SV. See an example of the sv_support_reads.tsv file below. 

| SV-ID | Supporting_reads (readname\~index1,readname\~index2...) |
| :--- | :--- |
| nv_SV1-ABCD1 | read_name1\~ABCD1,read_name2\~EFGH2 |
| nv_SV2-JKLM3 | read_name3\~JKLM3,read_name4\~NOPQ4,read_name5\~RSTU5 |

In order to find out what reads support the SV with SV-ID "nv_SV1-ABCD1", we can search this SV-ID in this file by using regular expression (e.g. `grep "nv_SV1-ABCD1" sv_support_reads.tsv`). The read names of the supporting reads will appear on the same line as the SV-ID and are separated by commas. The indexes (e.g. ABCD1, EFGH2) are an additional identification measure, please ignore it and just used the read names (e.g. read_name1, read_name2).