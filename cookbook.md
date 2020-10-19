# The GTS Cookbook
Here you will find examples of GTS tools in action.
This page will be a good starting point for getting to know the GTS command line tool.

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
$ gts select CDS ecoli.gb > ecoli_cds.gb
```

The argument given to the command is called a `selector`, the format of which is `[feature_key][/[qualifier][=regex]][[/[qualifier][=[regex]]...]`. Let's see some more examples to understand how this works. The following example returns the CDS which has the word "glucose" in the "product" qualifier.

```sh
$ gts select CDS/product=glucose ecoli.gb > ecoli_glucose_cds.gb
```

The next example returns all features with a "locus_tag" value of "b0001".

```sh
```