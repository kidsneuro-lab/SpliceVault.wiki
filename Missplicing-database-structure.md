### Database structure

#### Schema

misspl_app

#### Tables

**misspl_events_40k_hg19_tx** & **misspl_events_300k_hg30_tx**

| Column          | Description                                                  | Example         |
| --------------- | ------------------------------------------------------------ | --------------- |
| gene_tx_id      | Unique id (primary key) representing a unique gene/transcript | 29              |
| gene_name       | HGNC gene name                                               | CNN2            |
| tx_id           | Transcript name                                              | ENST00000562015 |
| canonical       | Flag indicating whether the transcript is canonical or not (1 or 0) | 0               |
| strand          | Transcript strand (+ or -)                                   | +               |
| assembly        | Assembly (hg19 or hg38)                                      | hg19            |
| transcript_type | Annotation source (ensembl, refseq, etc.)                    | Ensemble        |

**misspl_events_40k_hg19_events**

|Column                 |Description    |Example 1    |Example 2    |
|-----------------------|---------------|-------------|-------------|
|splice_site_pos        | Splice site position (G of the donor or G of the acceptor) |1026724      |1026724      |
|ss_type                | Whether splice site is a (donor or acceptor) |donor        |donor        |
|exon_no                | Exon that the splice site is adjacent to |1            |1            |
|splicing_event_class   | Type of splicing event<br />* exon skipping (annotated)<br/>* exon skipping<br/>* normal splicing<br/>* cryptic acceptor<br/>* cryptic donor |normal splicing|cryptic donor|
|event_rank             | Likelihood of event occuring. 1 is highest |1            |3            |
|in_gtex                | Whether mis-splicing event is observed in GTEx or not (TRUE or FALSE) |TRUE         |TRUE         |
|in_intropolis          | Whether mis-splicing event is observed in Intropolis or not (TRUE or FALSE) |TRUE         |FALSE        |
|missplicing_inframe    | Whether mis-splicing event is in frame or not (TRUE or FALSE) |TRUE         |TRUE         |
|gtex_sample_count      | No. of [GTEx v8](https://www.ncbi.nlm.nih.gov/projects/gap/cgi-bin/study.cgi?study_id=phs000424.v8.p2) samples event is observed in |7812         |1            |
|intropolis_sample_count| No. of [Intropolis](https://github.com/nellore/intropolis) samples event is observed in |2342         |0            |
|sample_count           | Total no. of samples event is observed in |10154        |1            |
|gtex_q99_uniq_map_reads| 99th percentile reads observed in GTEx |12           |4            |
|gtex_max_uniq_map_reads| Maximum no. of reads observed in GTEx |37           |4            |
|intropolis_max_reads   | Maximum no. of reads observed in Intropolis |55           |0            |
|gtex_multimap_flag     | Flag indicating whether multimapped reads are observed for this event in GTEx (1 or 0) |1            |0            |
|skipped_exons_count    | No. of exons skipped<br />**Note:** This is only populated if splicing_event_class is "exon skipping" or "exon skipping (annotated)" |             |             |
|skipped_exons_id       | IDs of exons skipped (e.g. 2 if only exon 2 is skipped, 2 ~ 3 if exons 2 and 3 are skipped).<br />**Note:** This is only populated if splicing_event_class is "exon skipping" or "exon skipping (annotated)" |             |             |
|cryptic_distance       | Distance of cryptic splice site (relative to donor or acceptor)<br />**Note:** This is only populated if splicing_event_class is "cryptic acceptor" or "cryptic donor" |             |-12          |
|chr                    | Chromosome for the splicing event |19           |19           |
|donor_pos              | Splicing event donor position |1026724      |1026712      |
|acceptor_pos           | Splicing event acceptor position |1026975      |1026975      |
|gene_tx_id             | Unique id (foreign key) representing a unique gene/transcript |29           |29           |

**misspl_events_40k_hg19_events**
|Column                 |Description    |Example 1    |Example 2    |
|-----------------------|---------------|-------------|-------------|
|splice_site_pos        |Splice site position (G of the donor or G of the acceptor)|35786660     |150407151    |
|ss_type                |Whether splice site is a (donor or acceptor)|donor        |donor        |
|exon_no                |Exon that the splice site is adjacent to|20           |2            |
|splicing_event_class   |Type of splicing event * exon skipping (annotated) * exon skipping * normal splicing * cryptic acceptor * cryptic donor|normal splicing|cryptic donor|
|event_rank             |Likelihood of event occuring. 1 is highest|1            |11           |
|in_gtex                |Whether mis-splicing event is observed in GTEx or not (TRUE or FALSE)|             |TRUE         |
|in_sra                 |Whether mis-splicing event is observed in SRA or not (TRUE or FALSE)|             |TRUE         |
|missplicing_inframe    |Whether mis-splicing event is in frame or not (TRUE or FALSE)|TRUE         |FALSE        |
|gtex_sample_count      |No. of [GTEx v8](http://snaptron.cs.jhu.edu/data/gtexv2/junctions.bgz) samples event is observed in|             |1            |
|max_uniq_reads         |Maximum unique GTEx reads|             |5            |
|sra_sample_count       |No. of [SRA](http://snaptron.cs.jhu.edu/data/srav3h/junctions.bgz) samples event is observed in|             |20           |
|sample_count           |Total no. of samples event is observed in|             |21           |
|skipped_exons_count    |No. of exons skipped Note: This is only populated if splicing_event_class is "exon skipping" or "exon skipping (annotated)"|             |             |
|skipped_exons_id       |IDs of exons skipped (e.g. 2 if only exon 2 is skipped, 2 ~ 3 if exons 2 and 3 are skipped). Note: This is only populated if splicing_event_class is "exon skipping" or "exon skipping (annotated)"|             |             |
|cryptic_distance       |Distance of cryptic splice site (relative to donor or acceptor) Note: This is only populated if splicing_event_class is "cryptic acceptor" or "cryptic donor"|             |-52          |
|chr                    |Chromosome for the splicing event|19           |5            |
|donor_pos              |Splicing event donor position|35786660     |150407203    |
|acceptor_pos           |Splicing event acceptor position|35788371     |150406961    |
|gene_tx_id             |Unique id (foreign key) representing a unique gene/transcript|22595        |17077        |

