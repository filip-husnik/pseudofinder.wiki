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
![Map](https://github.com/filip-husnik/pseudo-finder/blob/master/wiki_images/tremblaya_princeps_pcit_map.png)
![Visualize](https://github.com/filip-husnik/pseudo-finder/blob/master/wiki_images/tremblaya_princeps_pcit_3d.png)

## Candidatus Sodalis pierantonius
Reference: [Genome Degeneration and Adaptation in a Nascent Stage of Symbiosis](https://doi.org/10.1093/gbe/evt210)
![Map](https://github.com/filip-husnik/pseudo-finder/blob/master/wiki_images/sodalis_pierantonius_map.png)
![Visualize](https://github.com/filip-husnik/pseudo-finder/blob/master/wiki_images/sodalis_pierantonius_3d.png)

## Candidatus Sodalis glossinidius
Reference: [Massive genome erosion and functional adaptations provide insights into the symbiotic lifestyle of Sodalis glossinidius in the tsetse host](https://doi.org/10.1101/gr.4106106)
![Map](https://github.com/filip-husnik/pseudo-finder/blob/master/wiki_images/sodalis_glossinidius_map.png)
![Visualize](https://github.com/filip-husnik/pseudo-finder/blob/master/wiki_images/sodalis_glossinidius_3d.png)