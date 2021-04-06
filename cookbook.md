   * [The GTS Cookbook](#the-gts-cookbook)
      * [Downloading database entries with TogoWS.](#downloading-database-entries-with-togows)
      * [Printing the summary of a GenBank file.](#printing-the-summary-of-a-genbank-file)
      * [Filtering features.](#filtering-features)
      * [Querying feature information.](#querying-feature-information)
      * [Extracting sequences from the GenBank file.](#extracting-sequences-from-the-genbank-file)
      * [Inserting literal sequences.](#inserting-literal-sequences)
      * [Inserting the sequences of interest into another sequence.](#inserting-the-sequences-of-interest-into-another-sequence)
      * [Explore the tools yourself!](#explore-the-tools-yourself)

# The GTS Cookbook
Here you will find examples of GTS tools in action.
This page will be a good starting point for getting to know the GTS command line tool.

## Getting the GTS command line tool.
Installing the GTS command line tool is easy if you have Anaconda/Miniconda or Homebrew.
Simply run one of the following commands.

```sh
# Anaconda/Miniconda
$ conda install -c ktnyt gts-bio
# Homebrew
$ brew install go-gts/gts/gts-bio
```

If you do not, more information for installation can be found in the [README](https://github.com/go-gts/gts/blob/main/README.md).
You can also use the Docker image to follow through the cookbook.

```sh
$ docker run --rm -it ktnyt/gts-bio bash
```

## Downloading database entries with TogoWS.
You can download various database entries via TogoWS using the `togo` command.
For example, to download the GenBank file for _Escherichia coli_ str. K-12 substr. MG1655, complete genome:

```sh
$ togo entry nuccore NC_000913.3 > ecoli.gb
```

If you wish to learn more about TogoWS, visit their website at http://togows.org for detailed documentation.

## Printing the summary of a GenBank file.
It is useful to know the basic statistics about a GenBank file to find a starting point for your analysis or debugging your pipeline.
To get a brief report of the sequence and features in a GenBank file, use `gts summary`:

```sh
$ gts summary ecoli.gb
NC_000913.3 Escherichia coli str. K-12 substr. MG1655, complete genome
Sequence Summary
             Length:	4,641,652
                  A:	1,142,742
                  C:	1,180,091
                  G:	1,177,437
                  T:	1,141,382
Feature Summary
           Features:	9,900
               gene:	4,566
                CDS:	4,357
      repeat_region:	697
               tRNA:	86
              ncRNA:	72
     mobile_element:	49
       misc_feature:	48
               rRNA:	22
        misc_recomb:	1
         rep_origin:	1
             source:	1
Qualifier Summary
            db_xref:	40,383
               gene:	9,144
       gene_synonym:	9,144
          locus_tag:	9,144
            product:	4,537
        codon_start:	4,357
       transl_table:	4,357
         protein_id:	4,242
        translation:	4,242
          EC_number:	1,986
               note:	833
           rpt_type:	697
             pseudo:	300
        ncRNA_class:	72
mobile_element_type:	49
 ribosomal_slippage:	3
      transl_except:	3
           mol_type:	1
           organism:	1
recombination_class:	1
             strain:	1
         sub_strain:	1
//
```

As illustrated above, `gts summary` reports the length and composition of the sequence as well as the number of feature keys and qualifier names in the file.

## Filtering features.
Say we only care about the CDS features in the GenBank file. Filtering features is easy in GTS, as the `gts select` command provides a simple yet flexible interface for selecting specific features.

```sh
$ gts select CDS ecoli.gb > ecoli_select_cds.gb
```

To confirm that the features of interest are selected, we can pipe the output to `gts summary`.

```sh
$ gts select CDS ecoli.gb | gts summary
NC_000913.3 Escherichia coli str. K-12 substr. MG1655, complete genome
Sequence Summary
            Length:	4,641,652
                 A:	1,142,742
                 C:	1,180,091
                 G:	1,177,437
                 T:	1,141,382
Feature Summary
          Features:	4,358
               CDS:	4,357
            source:	1
Qualifier Summary
           db_xref:	21,595
       codon_start:	4,357
              gene:	4,357
      gene_synonym:	4,357
         locus_tag:	4,357
           product:	4,357
      transl_table:	4,357
        protein_id:	4,242
       translation:	4,242
         EC_number:	1,986
            pseudo:	115
ribosomal_slippage:	3
     transl_except:	3
          mol_type:	1
          organism:	1
            strain:	1
        sub_strain:	1
//
```

As we can see, only the CDS features (and the source which is mandatory) is remaining in the output. The argument given to the command is called a `selector`, the format of which is `[feature_key][/[qualifier][=regex]][[/[qualifier][=[regex]]...]`. Let's see some more examples to understand how this works. The following example returns the CDS which has the word "glucose" in the "product" qualifier.

```sh
$ gts select CDS/product=glucose ecoli.gb | gts summary
NC_000913.3 Escherichia coli str. K-12 substr. MG1655, complete genome
Sequence Summary
      Length:	4,641,652
           A:	1,142,742
           C:	1,180,091
           G:	1,177,437
           T:	1,141,382
Feature Summary
    Features:	23
         CDS:	22
      source:	1
Qualifier Summary
     db_xref:	110
 codon_start:	22
        gene:	22
gene_synonym:	22
   locus_tag:	22
     product:	22
  protein_id:	22
transl_table:	22
 translation:	22
   EC_number:	20
    mol_type:	1
    organism:	1
      strain:	1
  sub_strain:	1
//
```

The next example returns all features with a "locus_tag" value of "b0001".

```sh
$ gts select /locus_tag=^b0001$ ecoli.gb | gts summary
NC_000913.3 Escherichia coli str. K-12 substr. MG1655, complete genome
Sequence Summary
      Length:	4,641,652
           A:	1,142,742
           C:	1,180,091
           G:	1,177,437
           T:	1,141,382
Feature Summary
    Features:	3
         CDS:	1
        gene:	1
      source:	1
Qualifier Summary
     db_xref:	10
        gene:	2
gene_synonym:	2
   locus_tag:	2
 codon_start:	1
    mol_type:	1
    organism:	1
     product:	1
  protein_id:	1
      strain:	1
  sub_strain:	1
transl_table:	1
 translation:	1
//
```

We can also pass multiple selectors to the command. The following command will select all `rRNA`, `tRNA`, and `ncRNA` features.

```sh
$ gts select rRNA tRNA ncRNA ecoli.gb | gts summary
NC_000913.3 Escherichia coli str. K-12 substr. MG1655, complete genome
Sequence Summary
      Length:	4,641,652
           A:	1,142,742
           C:	1,180,091
           G:	1,177,437
           T:	1,141,382
Feature Summary
    Features:	181
        tRNA:	86
       ncRNA:	72
        rRNA:	22
      source:	1
Qualifier Summary
     db_xref:	684
        gene:	180
gene_synonym:	180
   locus_tag:	180
     product:	180
        note:	86
 ncRNA_class:	72
    mol_type:	1
    organism:	1
      strain:	1
  sub_strain:	1
//
```

## Querying feature information.
Retrieving various qualifier values from features to use for statistical analysis (such as enrichment analysis) is common practice. This can be achieved in GTS by using the `gts query` command. By default, `gts query` will report qualifier values that are common in all of the features. Here we will use rRNAs as an example.

```sh
$ gts select rRNA ecoli.gb | gts query
seq	feature	location	db_xref	gene	gene_synonym	locus_tag	product
NC_000913.3	rRNA	223771..225312	ASAP:ABE-0000677,ECOCYC:EG30090,EcoGene:EG30090,GeneID:944897	rrsH	ECK0201	b0201	16S ribosomal RNA
NC_000913.3	rRNA	225759..228662	ASAP:ABE-0000684,ECOCYC:EG30083,EcoGene:EG30083,GeneID:944900	rrlH	ECK0204	b0204	23S ribosomal RNA
NC_000913.3	rRNA	228756..228875	ASAP:ABE-0000686,ECOCYC:EG30076,EcoGene:EG30076,GeneID:944898	rrfH	ECK0205	b0205	5S ribosomal RNA
NC_000913.3	rRNA	complement(2726069..2726188)	ASAP:ABE-0008519,ECOCYC:EG30075,EcoGene:EG30075,GeneID:947070	rrfG	ECK2586	b2588	5S ribosomal RNA
NC_000913.3	rRNA	complement(2726281..2729184)	ASAP:ABE-0008521,ECOCYC:EG30082,EcoGene:EG30082,GeneID:947585	rrlG	ECK2587	b2589	23S ribosomal RNA
NC_000913.3	rRNA	complement(2729616..2731157)	ASAP:ABE-0008525,ECOCYC:EG30089,EcoGene:EG30089,GeneID:947071	rrsG	ECK2589	b2591	16S ribosomal RNA
NC_000913.3	rRNA	complement(3423423..3423542)	ASAP:ABE-0010740,ECOCYC:EG30091,EcoGene:EG30091,GeneID:947771	rrfF	ECK3259; rrfD-beta; rrfDbeta; rrvD	b3272	5S ribosomal RNA
NC_000913.3	rRNA	complement(3423668..3423787)	ASAP:ABE-0010744,ECOCYC:EG30073,EcoGene:EG30073,GeneID:947769	rrfD	ECK3261	b3274	5S ribosomal RNA
NC_000913.3	rRNA	complement(3423880..3426783)	ASAP:ABE-0010746,ECOCYC:EG30080,EcoGene:EG30080,GeneID:947773	rrlD	ECK3262	b3275	23S ribosomal RNA
NC_000913.3	rRNA	complement(3427221..3428762)	ASAP:ABE-0010753,ECOCYC:EG30087,EcoGene:EG30087,GeneID:947777	rrsD	ECK3265	b3278	16S ribosomal RNA
NC_000913.3	rRNA	3941808..3943349	ASAP:ABE-0012279,ECOCYC:EG30086,EcoGene:EG30086,GeneID:948270	rrsC	ECK3750	b3756	16S ribosomal RNA
NC_000913.3	rRNA	3943704..3946607	ASAP:ABE-0012283,ECOCYC:EG30079,EcoGene:EG30079,GeneID:948268	rrlC	ECK3752	b3758	23S ribosomal RNA
NC_000913.3	rRNA	3946700..3946819	ASAP:ABE-0012285,ECOCYC:EG30072,EcoGene:EG30072,GeneID:948273	rrfC	ECK3753	b3759	5S ribosomal RNA
NC_000913.3	rRNA	4035531..4037072	ASAP:ABE-0012579,ECOCYC:EG30084,EcoGene:EG30084,GeneID:948332	rrsA	ECK3843	b3851	16S ribosomal RNA
NC_000913.3	rRNA	4037519..4040423	ASAP:ABE-0012586,ECOCYC:EG30077,EcoGene:EG30077,GeneID:948341	rrlA	ECK3846	b3854	23S ribosomal RNA
NC_000913.3	rRNA	4040517..4040636	ASAP:ABE-0012588,ECOCYC:EG30070,EcoGene:EG30070,GeneID:948345	rrfA	ECK3847	b3855	5S ribosomal RNA
NC_000913.3	rRNA	4166659..4168200	ASAP:ABE-0012991,ECOCYC:EG30085,EcoGene:EG30085,GeneID:948466	rrsB	ECK3960	b3968	16S ribosomal RNA
NC_000913.3	rRNA	4168641..4171544	ASAP:ABE-0012995,ECOCYC:EG30078,EcoGene:EG30078,GeneID:948473	rrlB	ECK3962	b3970	23S ribosomal RNA
NC_000913.3	rRNA	4171637..4171756	ASAP:ABE-0012997,ECOCYC:EG30071,EcoGene:EG30071,GeneID:948471	rrfB	ECK3963	b3971	5S ribosomal RNA
NC_000913.3	rRNA	4208147..4209688	ASAP:ABE-0013103,ECOCYC:EG30088,EcoGene:EG30088,GeneID:948511	rrsE	ECK3999	b4007	16S ribosomal RNA
NC_000913.3	rRNA	4210043..4212946	ASAP:ABE-0013107,ECOCYC:EG30081,EcoGene:EG30081,GeneID:948509	rrlE	ECK4001	b4009	23S ribosomal RNA
NC_000913.3	rRNA	4213040..4213159	ASAP:ABE-0013109,ECOCYC:EG30074,EcoGene:EG30074,GeneID:948516	rrfE	ECK4002	b4010	5S ribosomal RNA
```

There are a multitude of available options in `gts query`. Use `gts query --help` to print option information, or see the full documentation using `man gts-query` (if you have the documentation installed). An [online manual](https://go-gts.github.io/gts/gts-query.1.html) is also available.

```sh
$ gts query --help
gts query: query information from the given sequence

usage: gts query [--version] [-h | --help] [<args>] <seqin>

positional arguments:
  <seqin>               input sequence file (may be omitted if standard input
                        is provided)

optional arguments:
  -d <delimiter>, --delimiter=<delimiter>
                        string to insert between columns
  --empty               allow missing qualifiers to be reported
  --no-cache            do not use or create cache
  -n <name> [-n <name> ...]
                        qualifier name(s) to select
  --no-header           do not print the header line
  --no-key              do not report the feature key
  --no-location         do not report the feature location
  -o <output>, --output=<output>
                        output table file (specifying `-` will force standard
                        output)
  --source              include the source feature(s)
  -t <separator>, --separator=<separator>
                        string to insert between qualifier values
```

## Extracting sequences from the GenBank file.
Sequences corresponding to the feature regions can be extracted using the `gts extract` command. This is a good example of demonstrating the power of `gts select`. The following command will extract the CDS feature sequences.

```sh
$ gts select CDS ecoli.gb | gts extract > ecoli_cds.gb
```

Let's check out the summary of the first sequence extracted by piping the output to the `gts pick` command.

```sh
$ gts select CDS ecoli.gb | gts extract | gts pick 1 | gts summary
NC_000913.3 Escherichia coli str. K-12 substr. MG1655, complete genome
Sequence Summary
      Length:	66
           A:	21
           C:	22
           G:	12
           T:	11
Feature Summary
    Features:	2
         CDS:	1
      source:	1
Qualifier Summary
     db_xref:	6
 codon_start:	1
        gene:	1
gene_synonym:	1
   locus_tag:	1
    mol_type:	1
    organism:	1
     product:	1
  protein_id:	1
      strain:	1
  sub_strain:	1
transl_table:	1
 translation:	1
//
```

We can see that this CDS sequence is very short. To see which feature was extracted, use `gts query` to print the information. 

```sh
$ gts select CDS ecoli.gb | gts extract | gts pick 1 | gts query
seq	feature	location	codon_start	db_xref	gene	gene_synonym	locus_tag	product	protein_id	transl_table	translation
NC_000913.3	CDS	1..66	1	UniProtKB/Swiss-Prot:P0AD86,ASAP:ABE-0000006,ECOCYC:EG11277,EcoGene:EG11277,GeneID:944742	thrL	ECK0001	b0001	thr operon leader peptide	NP_414542.1	11	MKRISTTITTTITITTGNGAG
```

`gts extract` is also able to select regions relative to the feature locations by passing extra `locator` arguments. The following command will extract regions from 20 bases upstream to 20 bases downstream of the start codon for each CDS.

```sh
$ gts select CDS ecoli.gb | gts extract ^-20..^+20 > ecoli_cds_upstream.gb
```

## Inserting literal sequences.
Now with a file of CDS sequences, you may want to insert sequences like primers into the start and end of each CDS. In the following example, we use `gts insert` to attach the sticky ends of a _HindIII_ digestion site.

```sh
$ gts select CDS ecoli.gb | gts extract | gts insert ^ @agct | gts insert $ @tcga > ecoli_cds_insert.gb
```

The first argument of `gts insert` is called a [locator](https://go-gts.github.io/gts/gts-locator.7.html), which is used to identify the location in which the sequence should be inserted. In this case, `^` and `$` are specified, pointing to the start and end of the sequence respectively. The second argument specifies the guest sequence, which will normally be interpreted as a file, but if an `@` is prepended the sequence will be interpreted literally. Let's see how this changed our output by looking at the summary of the first sequence.

```sh
$ gts select CDS ecoli.gb | gts extract | gts insert ^ @agct | gts insert $ @tcga | gts pick 1 | gts summary
NC_000913.3 Escherichia coli str. K-12 substr. MG1655, complete genome
Sequence Summary
      Length:	74
           A:	23
           C:	24
           G:	14
           T:	13
Feature Summary
    Features:	2
         CDS:	1
      source:	1
Qualifier Summary
     db_xref:	6
 codon_start:	1
        gene:	1
gene_synonym:	1
   locus_tag:	1
    mol_type:	1
    organism:	1
     product:	1
  protein_id:	1
      strain:	1
  sub_strain:	1
transl_table:	1
 translation:	1
//
```

As you can see, the length of the sequence has grown to 74 bases from the original 66. We can confirm that the sequences were successfully inserted by observing the output in FASTA format.

```sh
$ gts select CDS ecoli.gb | gts extract | gts insert ^ @agct | gts insert $ @tcga | gts pick 1 -F fasta
>NC_000913.3 Escherichia coli str. K-12 substr. MG1655, complete genome
agctatgaaacgcattagcaccaccattaccaccaccatcaccattaccacaggtaacggtgcgggctga
tcga
```

The sequence has `agct` before the CDS and `tcga` after the CDS. We can also check to see that the CDS feature has been translated accordingly by passing the output to `gts query`.

```sh
$ gts select CDS ecoli.gb | gts extract | gts insert ^ @agct | gts insert $ @tcga | gts pick 1 | gts query
seq	feature	location	codon_start	db_xref	gene	gene_synonym	locus_tag	product	protein_id	transl_table	translation
NC_000913.3	CDS	5..70	1	UniProtKB/Swiss-Prot:P0AD86,ASAP:ABE-0000006,ECOCYC:EG11277,EcoGene:EG11277,GeneID:944742	thrL	ECK0001	b0001	thr operon leader peptide	NP_414542.1	11	MKRISTTITTTITITTGNGAG
```

The starting position of the location has been shifted by four, accommodating for the four extra bases inserted upstream.

## Inserting the sequences of interest into another sequence.
The example above illustrated how guest sequences can be inserted into the working sequences. In some cases the opposite may be desirable, such as inserting the prepared sequences into an expression vector to create a catalogue of vectors. This can be achieved using `gts infix` which is very similar to `gts insert`. First we must prepare some host vector. Here we will use the _pBAT5_ as an example, and insert the CDS sequences into the _HindIII_ digestion site located at position 115. Use one of the following commands or manually download the pBAT5 sequence from pepcore, which is (as far as the author knows) not available via TogoWS.

```sh
$ curl -LO https://www.embl.de/pepcore/pepcore_services/cloning/gb/pBAT5.txt
# or
$ wget https://www.embl.de/pepcore/pepcore_services/cloning/gb/pBAT5.txt
```

The following is the insertion command.

```sh
$ gts select CDS ecoli.gb | gts extract | gts insert ^ @agct | gts insert $ @tcga | gts infix 115 pBAT5.txt > ecoli_cds_vectors.gb
```

We can then use tools like `gts pick`, `gts summary`, and `gts query` to verify that the sequences have been successfully inserted.

```sh
$ gts select CDS ecoli.gb | gts extract | gts insert ^ @agct | gts insert $ @tcga | gts infix 115 pBAT5.txt | gts pick 1 | gts summary
 pBAT5
Sequence Summary
      Length:	4,458
           A:	1,106
           C:	1,143
           G:	1,147
           T:	1,062
Feature Summary
    Features:	8
         CDS:	3
    promoter:	2
  rep_origin:	1
      source:	1
  terminator:	1
Qualifier Summary
        gene:	7
     db_xref:	6
       label:	6
        note:	6
    vntifkey:	6
 codon_start:	1
gene_synonym:	1
   locus_tag:	1
    mol_type:	1
    organism:	1
     product:	1
  protein_id:	1
      strain:	1
  sub_strain:	1
transl_table:	1
 translation:	1
//
```

```sh
$ gts select CDS ecoli.gb | gts extract | gts insert ^ @agct | gts insert $ @tcga | gts infix 115 pBAT5.txt | gts pick 1 | gts query
seq	feature	location	gene
pBAT5	promoter	1..19	T7 prom
pBAT5	CDS	119..184	thrL
pBAT5	terminator	234..362	T7 term
pBAT5	CDS	complement(747..1838)	lacI reg
pBAT5	promoter	2528..2556	amp prom
pBAT5	CDS	2598..3458	amp marker
pBAT5	rep_origin	3613..4232	pBR322 origin
```

We can also explicitly query the source feature to see that indeed the source feature from the original _E. coli_ file has been preserved to this file.

```sh
$ gts select CDS ecoli.gb | gts extract | gts insert ^ @agct | gts insert $ @tcga | gts infix 115 pBAT5.txt | gts pick 1 | gts select source | gts query --source
seq	feature	location	db_xref	mol_type	organism	strain	sub_strain
pBAT5	source	119..184	taxon:511145	genomic DNA	Escherichia coli str. K-12 substr. MG1655	K-12	MG1655
```

## Caching (automated intermediate file generation).
You may have noticed that some tools take time to run the first time, but is quick to execute the second time. This is the result of a caching system that essentially generates intermediate files automatically in the background. The benefits of a cache system is especially evident when executing commands like `gts insert`, `gts infix`, and `gts pick`, as large numbers of sequences are read and parsed. The GTS GenBank parser is quite fast: about 2-3x faster than BioPython for reading the _E. coli_ genome file and extracted sequence files, but still can feel slow when reading large numbers of sequences. In the case of the pipeline above, reading the the sequence file containing the sequences for each CDS of _E. coli_ takes around 2.5 to 3 seconds. We can circumvent parsing entirely by intelligently generating cache files which can be referenced when the same command is invoked for the second time with the same inputs and options.

Although there are many benefits to caching, there is a tradeoff: saving intermediate files requires disk space. In order to minimize the footprint on the system, GTS compresses the cache file contents. This greatly reduces the output size of tools mentioned above, as most of their metadata are identical, resulting in very efficient compression even with a fast algorithm. Currently, GTS uses the DEFLATE algorithm with the fastest setting with compression.

## Explore the tools yourself!
This is just a brief overview of the multitude of manipulations that can be performed using GTS. There are commands for searching for oligomers, defining new features, rotating the coordinates of a circular sequence, and more. By installing the bash and zsh completion scripts you can easily find out what tools are available through shell completion, and by passing the `-h` or `--help` flag the commands will print a brief explanation of the command and its options. You can additionally look up manpages if they were installed, or refer to the [online manual](https://go-gts.github.io/gts/).

If you have trouble using the software, stumble upon a bug, or have an idea for enhancements, we encourage you to open issues and pull requests to this repository. Our mission is to provide a tool with the best user experience possible, and more features to make our tools accessible to a wider audience (e.g. REST APIs and web interfaces) are on the way.