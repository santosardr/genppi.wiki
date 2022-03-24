Welcome to the genppi wiki!

# Source code
As promised, considering we finally publish the article, we open-sourced genppi's code.

# Predicting for low amino acid identity proteins
Our software poses challenges even for ourselves, the creators. There is no manual about how to accomplish a perfect interaction network. I needed to generate an interaction network comprising 224 genomes of the Desulfobacterales Order. We were not able to create a trustable network, a network with an unbiased degree distribution, using the GENPPI default parameters. The GENPPI compiled versions are limited to the parameters -aadifflimit 0 -aacheckminlimit 18. However, we must relax the amino acid identity with -aadifflimit 3 to create interactions among the alpha, beta, and gamma Coenzyme-B sulfoethylthiotransferase subunits. The only way to achieve such a task is by modifying the code from:

```Lisp
                 (setf aadifflimit  (if parametervalue
                                       (if (numberp (read-from-string parametervalue))
                                         (if (<= (parse-integer parametervalue) 1) 
                                           (parse-integer parametervalue)
```

To

```Lisp
                 (setf aadifflimit  (if parametervalue
                                       (if (numberp (read-from-string parametervalue))
                                         (if (<= (parse-integer parametervalue) 3) 
                                           (parse-integer parametervalue)
```

There is a strong motivation for applying such a restriction in the source code. The potential pan-genome size is enormous for -aadifflimit greater than 1. It is not practical to run GENPPI with 224 genomes and use the -aadifflimit 3 parameter. Our workaround was to choose two close related genomes, including the specific one for further analysis, and predict an interaction network for this pair using -aadifflimit 3. 

```bash
genppi-lowidentity -aadifflimit 3 -aacheckminlimit 18  -dir pair/
```

We also ran the analysis of the 224 genomes. 

```bash
genppi -expt dynamic -ws 20 -ppcomplete -ppdifftolerated 1 -ppaadifflimit 1\ 
                   -aadifflimit 0 -aacheckminlimit 18 -dir full/
```
To create a final interaction network, we blended the interaction networks of our target genome from both folders (pair and full), resulting in a not biased degree distribution. There were about 12 thousand out of 112 thousand edges in common between both webs. However, GEPHI joined them, summing the weights.

![Degree Distribution](https://github.com/santosardr/genppi/raw/ec8e968d82337a535b5b8680c13ac3fe9e6ff9e8/doc/degree-distribution.png)

# Protein files are not ordered like in chromosomes

The GENPPI algorithm provides us predictions about conserved genetic neighborhoods considering proteins sequences ordered in FASTA files just like they are arranged in chromosomes. In general, monotonic order for the locus_tag is expected for protein files downloaded from the NCBI. I use to check the genomes I intend to analyze with GENPPI with this bash script:
```bash
for file in *.faa; do awk 'BEGIN{previous=0;errors=0;} />/{ current=gensub(/>([A-Za-z]+)([0-9]+)\.[0-9]/, "\\2","g",$0); if(previous>current){errors++;}; previous=current;}END{printf "SORTING ERRORS %d in %s\n", errors, FILENAME;}' $file; done
```
The regular expression in this script tries to find out locus tag in this format: 
```text
>AID41434.1
>AID41435.1
>AID41436.1
>AID41437.1
>AID41438.1
>AID41439.1
>AID41440.1
...
```
However, for a set of in-house genomes, it's possible that such an order in protein identification is not preserved. In this case, I recommend splitting multifasta files and rejoining them in another file. The idea is to let the operational system sort the files for us. For instance, one can use my "splitfasta.c" code present in the src folder of this Github repository. Another possibility is the "seqretsplit" from the EMBOSS package. After splitting sequences into separate files within a folder, combine those again. Here I used the Linux OS program cat for the job.
```bash
cat genome_sequences/* > genome_monotonic_ordered.
```
Cheers,
Anderson Santos
