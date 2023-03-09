Welcome to the Bioinfo wiki!
<!-- Improved compatibility of back to top link: See: https://github.com/othneildrew/Best-README-Template/pull/73 -->
<a name="readme-top"></a>
<!--
*** Thanks for checking out the Best-README-Template. If you have a suggestion
*** that would make this better, please fork the repo and create a pull request
*** or simply open an issue with the tag "enhancement".
*** Don't forget to give the project a star!
*** Thanks again! Now go create something AMAZING! :D
-->



<!-- PROJECT SHIELDS -->
<!--
*** I'm using markdown "reference style" links for readability.
*** Reference links are enclosed in brackets [ ] instead of parentheses ( ).
*** See the bottom of this document for the declaration of the reference variables
*** for contributors-url, forks-url, etc. This is an optional, concise syntax you may use.
*** https://www.markdownguide.org/basic-syntax/#reference-style-links
-->




# SRA download from NCBI

_`Paired-end libraries were generated for each sample and sequenced with an Illumina Hi-Seq 2000. The data supporting the results of this article have been deposited in NCBI’s Gene Expression Omnibus [[48](https://bmcgenomics.biomedcentral.com/articles/10.1186/1471-2164-15-1183#ref-CR48), [49](https://bmcgenomics.biomedcentral.com/articles/10.1186/1471-2164-15-1183#ref-CR49)] and are accessible through GEO Series accession number GSE62112 (http://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE62112).`_


## search SRA list
use SRA run selector
`https://www.ncbi.nlm.nih.gov/Traces/study/?acc=GSE62112&o=acc_s%3Aa&s=SRR1604821,SRR1604822,SRR1604823,SRR1604824,SRR1604825,SRR1604826,SRR1604827,SRR1604828,SRR1604829,SRR1604830,SRR1604831,SRR1604832,SRR1604833,SRR1604834,SRR1604835,SRR1604836,SRR1604837,SRR1604838,SRR1604839,SRR1604840,SRR1604841,SRR1604842,SRR1604843,SRR1604844,SRR1604845,SRR1604846,SRR1604847,SRR1604848,SRR1604849,SRR1604850,SRR1604851,SRR1604852,SRR1604853,SRR1604854,SRR1604855,SRR1604856,SRR1604857,SRR1604858,SRR1604859,SRR1604860,SRR1604861,SRR1604862`

## select all seq, click on "accession list"
>>> download  SRR_Acc_List.txt


`# go to epaulard /`
`dru@orca:[/scratch2/genomes/dru/Botryllus/RNAseq_mapping/hifiasm_mapping.2023-03-08/RodriguezD_RNAseq_2014]: cat download_sra.sh`
`#!/usr/bin/env bash`
`# download data from liste file`
`#`
`#`
`# caution file does not contains the first SRA (already downloaded)`

`#liste :`



`file=SRR_Acc_List.txt`
`cat $file | parallel -j 10 fasterq-dump --split-files {}`



> > ``#SRR_Acc_List.txt:``
> > ``#  SRR1604821``
> > ``#  SRR1604822``
> > ``#  SRR1604823``
> > ``#  SRR1604824``
> > ``#  SRR1604825``
> > ``#  SRR1604826``
> > ``#  SRR1604827``
> > ``#  SRR1604828``
> > ``#  SRR1604829``
> > ``#  SRR1604830``
> > ``#  SRR1604831``
> > ``#  SRR1604832``
> > ``#  SRR1604833``
> > ``#  SRR1604834``
> > ``#  SRR1604835``
> > ``# ...``


## compresser les fastq : 
`for i in *fastq;do echo $i;gzip $i;done`
SRR1604821_1.fastq ...
## parallel command...
ls *fastq |parallel -j 20 gzip {}

## c'est tout !