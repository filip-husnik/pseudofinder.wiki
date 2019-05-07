<p align="center">
<h1 align="center">Pseudofinder</h1>
<h5 align="center">Welcome to the pseudofinder wiki! Here you will find some examples of the results from this program.</h5>
</p>
<br>

## Table of contents
- [Introduction](#introduction)
- [Candidatus Tremblaya princeps PCIT](#candidatus-tremblaya-princeps-PCIT)
- [Candidatus Sodalis pierantonius](#candidatus-sodalis-pierantonius)
- [Candidatus Sodalis glossinidius](##candidatus-sodalis-glossinidius)

## Introduction
Below you will find examples of genomes annotated with a combination of [Prokka](https://github.com/tseemann/prokka) and Pseudofinder using default settings and the [UniProtKB/Swiss-Prot database](https://www.uniprot.org). 

This was done using the following script:
```bash
prokka --rfam --compliant [genome.fa]

python3 pseudofinder annotate \
    --genome [prokka_annotation.gbk] \
    --outprefix [prefix] \
    --database [uniprot/swiss-prot database]

python3 pseudofinder visualize \
    --genome [prokka_annotation.gbk] \
    --outprefix [prefix] \
    --blastp [blastp_output] \
    --blastx [blastx_output] \
    --logfile [log]
```

## Candidatus Tremblaya princeps PCIT
### Reference
[An Interdependent Metabolic Patchwork in the Nested Symbiosis of Mealybugs](https://doi.org/10.1016/j.cub.2011.06.051)

### Results
The <i>Tremblaya princeps</i> genome annotation from McCutcheon & von Dohlen was reanalyzed using the suggested workflow (shown above), resulting in 23 total flags from Pseudofinder. There were also 9 pseudogenes from the original annotation that were not detected by pseudofinder, resulting in 32 total pseudogene flags. Each flag is described in the table below. 

| Ref. gene name | Prokka gene name | Ref. pseudogene flag | Pseudofinder flag | Note                                                                                                                                                                                          |
|----------------|------------------|----------------------|-------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| mnmG           | mnmG             | Yes                  | Yes               |                                                                                                                                                                                               |
| argS           | hypothetical     | Yes                  | Yes               |                                                                                                                                                                                               |
| mraW           | rmsH             | Yes                  | Yes               |                                                                                                                                                                                               |
| cysS           | cysS             | Yes                  | Yes               |                                                                                                                                                                                               |
| mnmA           | mnmA             | Yes                  | Yes               |                                                                                                                                                                                               |
| argH           | argH             | Yes                  | Yes               |                                                                                                                                                                                               |
| grpE           | grpE             | Yes                  | Yes               |                                                                                                                                                                                               |
| ssb            | ssb              | Yes                  | Yes               |                                                                                                                                                                                               |
| ndk            | not annotated    | Yes                  | Yes               |                                                                                                                                                                                               |
| lpd            | lpd              | Yes                  | Yes               |                                                                                                                                                                                               |
| mnmE           | mnmE             | Yes                  | No                | Pseudofinder did not flag due to too few hits (1) in database used, despite gene being 55% of the length of blast hit                                                                         |
| rplV           | not annotated    | Yes                  | No                | Both prokka and pseudofinder did not detect this gene                                                                                                                                         |
| carB           | hypothetical     | Yes                  | No                | Prokka detected 3 hypothetical proteins in this region. Pseudofinder did not flag because none of them had hits to the database                                                               |
| argF           | not annotated    | Yes                  | No                | Both prokka and pseudofinder did not detect this gene                                                                                                                                         |
| rpoD           | rpoD             | Yes                  | No                | Gene is 65.7% length of average gene length, narrowly escaping threshold (65%)                                                                                                                |
| mviN           | murJ             | Yes                  | No                | Pseudofinder did not flag due to too few hits (1) in database used, despite gene being 31% of the length of blast hit                                                                         |
| aceF           | hypothetical     | Yes                  | No                | Prokka detected 2 hypothetical proteins in this region. Pseudofinder did not flag because neither of them had hits to the database                                                            |
| TPPCIT_150     | not annotated    | Yes                  | No                | Both prokka and pseudofinder did not detect this gene                                                                                                                                         |
| TPPCIT_152     | hisZ             | Yes                  | No                | Pseudofinder did not flag because this gene did not have any hits to the database                                                                                                             |
| dnaX           | dnaX             | No                   | Yes               | ORF is 56.2% of average length for this gene (# of hits = 15)                                                                                                                                 |
| Not annotated  | grpE             | No                   | Yes               | ORF is 57.6% of average length for this gene (# of hits = 15)                                                                                                                                 |
| smpB           | hypothetical     | No                   | Yes               | ORF is 56.0% of average length for this gene (# of hits = 3)                                                                                                                                  |
| talB           | hypothetical     | No                   | Yes               | Prokka detected 2 hypothetical proteins in this region. Pseudofinder flagged the intergenic space but did not flag the hypothetical proteins because neither of them had hits to the database |
| prs            | prs              | No                   | Yes               | ORF is 62.3% of average length for this gene (# of hits = 15)                                                                                                                                 |
| rpsL           | rpsL             | No                   | Yes               | Gene appears to overlap with adjacent rpoC. The prokka annotation is truncated, and therefore annotated as pseudogene                                                                                  |
| TPCIT_006      | tsaD             | No                   | Yes               | ORF is 50.0% of average length for this gene (# of hits = 15)                                                                                                                                 |
| ilvB           | not annotated    | No                   | Yes               | Recovered unannotated gene (vs prokka) and extended annotation to include start codon (vs McCutheon & von Dohlen)                                                                                             |
| not annotated  | not annotated    | No                   | Yes               | Recovered from intergenic space, Pos 87756 - 88004                                                                                                                                            |
| rpmJ           | not annotated    | No                   | Yes               | Recovered unannotated gene (vs prokka)                                                                                                                                                        |
| rpsQ           | not annotated    | No                   | Yes               | Recovered unannotated gene (vs prokka)                                                                                                                                                        |
| rpmH           | not annotated    | No                   | Yes               | Recovered unannotated gene (vs prokka)                                                                                                                                                        |
| TPCIT_040      | not annotated    | No                   | Yes               | Recovered unannotated gene (vs prokka)                                                                                                                                                        |

Of the 23 pseudogene flags from Pseudofinder, 10 matched perfectly to the original annotation. There were also 7 new candidate pseudogenes uncovered, and 6 genes that were not detected by Prokka but were recovered by Pseudofinder. Lastly, there were 9 missed previously annotated pseudogenes. As shown in the table above, these pseudogenes were mostly missed due to lack of similar genes in the database used.

![Pie chart](https://github.com/filip-husnik/pseudo-finder/blob/master/wiki_images/tremblaya_princeps_pcit_piechart.png)

Genome plots such as the one shown below are generated with every annotation run of pseudofinder, showing the original genes on the inner track in blue and the pseudogene candidates on the outer track in red.

![Map](https://github.com/filip-husnik/pseudo-finder/blob/master/wiki_images/tremblaya_princeps_pcit_map.png)

The visualize command shows how the sensitivity of pseudogene detection can be modified through various combinations of settings.

![Visualize](https://github.com/filip-husnik/pseudo-finder/blob/master/wiki_images/tremblaya_princeps_pcit_3d.png)

## Candidatus Sodalis pierantonius
Reference: [Genome Degeneration and Adaptation in a Nascent Stage of Symbiosis](https://doi.org/10.1093/gbe/evt210)

This genome is too large to make as detailed of a comparison as shown above with <i>Tremblaya princeps</i>, but shows how Pseudofinder can scale up to larger bacterial genomes.

![Map](https://github.com/filip-husnik/pseudo-finder/blob/master/wiki_images/sodalis_pierantonius_map.png)
![Visualize](https://github.com/filip-husnik/pseudo-finder/blob/master/wiki_images/sodalis_pierantonius_3d.png)

## Candidatus Sodalis glossinidius
Reference: [Massive genome erosion and functional adaptations provide insights into the symbiotic lifestyle of Sodalis glossinidius in the tsetse host](https://doi.org/10.1101/gr.4106106)

As with Candidatus <i>Sodalis pierantonius</i>, the visualizations below show how Pseudofinder can function on larger bacterial genomes.

![Map](https://github.com/filip-husnik/pseudo-finder/blob/master/wiki_images/sodalis_glossinidius_map.png)
![Visualize](https://github.com/filip-husnik/pseudo-finder/blob/master/wiki_images/sodalis_glossinidius_3d.png)