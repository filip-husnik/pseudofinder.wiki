<p align="center">
<h1 align="center">Pseudofinder</h1>
<h5 align="center">Automated detection of pseudogene candidates in prokaryotic genomes.</h5>
</p>
<br>

Pseudofinder is a bioinformatics tool that detects [pseudogene candidates](https://en.wikipedia.org/wiki/Pseudogene) from annotated genbank files of bacterial and archaeal genomes.

It has been tested mostly on genbank (.gbf/.gbk) files annotated by [Prokka](https://github.com/tseemann/prokka) with the `--compliant` flag (i.e. including both /gene and /CDS annotations).

There are alternative programs for pseudogene finding and annotation (e.g. the [NCBI Prokaryotic Genome Annotation Pipeline](https://www.ncbi.nlm.nih.gov/genome/annotation_prok/)), but to the best of our knowledge, none of them are open source or allow easy fine-tuning of parameters.

## Citing Pseudofinder

Pseudofinder is developed by Mitch Syberg-Olsen<sup>1</sup>, Arkadiy Garber<sup>2</sup>, Patrick Keeling<sup>1</sup>, John McCutcheon<sup>2</sup>, and Filip Husnik<sup>3</sup>.

<sup>1</sup> University of British Columbia, Vancouver, Canada

<sup>2</sup> Arizona State University, Tempe, Arizona, USA

<sup>3</sup> Okinawa Institute of Science and Technology, Okinawa, Japan

If it was useful for your work, please cite it as:

Syberg-Olsen MJ*, Graber AI*, Keeling PJ, McCutcheon JP, Husnik F. Pseudofinder: detection of pseudogenes in prokaryotic genomes, bioRxiv 2021, doi: https://doi.org/10.1101/2021.10.07.463580. GitHub repository: https://github.com/filip-husnik/pseudofinder/.

*Co-first authors.

Please also cite various dependencies used by Pseudofinder.
