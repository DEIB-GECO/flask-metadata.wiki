### Example 1 (i.e., standardized disease field content from multiple sources)
Let us suppose we are interested in data regarding prostate adenocarcinoma disorder.
In particular we need data aligned to reference genome GRCh38.

If we perform the following query:

`{ "disease": [ "prostate adenocarcinoma" ], "assembly": [ "grch38" ] }`

we retrieve 2 items from CISTROME, 41 items from ENCODE,  and 4778 items from GDC (TCGA program) as it can be observed in the "SOURCE COUNT" tab. 
<img src="images/prostate_adenocarcinoma.png" width="500">

The "DATASET COUNT" tab, instead shows that the items are stored in 1 dataset from CISTROME, two different datasets from ENCODE, and 7 different datasets from GDC (TCGA program).

<img src="images/prostate_adenocarcinoma_ds.png" width="500">

Items can be easily browsed from the "RESULT ITEMS" tab. 

### Example 2 (i.e., towards big data)
Let us suppose we are interested in analyzing copy number variation and RNA binding protein data, in the specific context of adrenal gland tissue.

The query to be performed is:

`{ "tissue": [ "adrenal gland" ], "feature": [ "copy number variation", "rna binding protein" ] }`.

The result are 8 items from ENCODE and a big number of items (478 + 960) from the TCGA and GDC (which includes TCGA in GRCh38 assembly).

### Example 3 (i.e., synonym enriched search)
Let us suppose we are interested in retrieving data from a ChIP-seq experiment performed on the cell line GM12878; data should be aligned to reference genome hg19 and the processed data format should be broadpeak.

If we perform the following query:

`{ "cell": [ "gm12878", "gm12878 lymphoblastoid cells" ], "assembly": [ "hg19" ], "format": [ "broadpeak" ], "technique": [ "chip-seq" ] }`

we retrieve 8 items from ENCODE and 11 items from Roadmap Epigenomics.

<img src="images/gm12878.png" width="500">

In particular, 8 are stored in the dataset HG19_ENCODE_BROAD_2018_12, and 11 are stored in the dataset HG19_ROADMAP_EPIGENOMICS_BROAD, as it can be observed in the "DATASET COUNT" tab. 

<img src="images/gm12878_ds.png" width="500">

Items can be easily browsed from the "RESULT ITEMS" tab. 

Note that equivalent results are achieved if we select `"cell": [ "gm12878" ]` instead of `"cell": [ "gm12878", "gm12878 lymphoblastoid cells" ]`, but enabling the "Synonym" option in the "General settings" area at the top of the interface.

Indeed, "gm12878" and "gm12878 lymphoblastoid cells" are stored as synonyms in our knowledge graph; therefore, it is sufficient to specify one of the two to retrieve items related to both.

### Example 4 (i.e., experimental and annotation data)
Let us suppose we are interested in both exon quantification data and annotations about exons.

By performing the query: 

`{ "content_type": [ "exon", "exon quantifications" ] }`

the obtained results are 168 exon quantification items from ENCODE, 6 exon annotation items from GENCODE, and 2 exon annotation items from REFSEQ.
<img src="images/exon.png" width="500">

### Example 5 (i.e., searching for replicates)
Let us suppose we are interested in finding items that are four different replicates of the same biological sample.

By performing the query:

`{ "tech_replicate_num": [ 4 ] }`

it is possible to find items such as the following:
<img src="images/example5_replicate.png" width="500">

For example, the item ENCFF463ELL is derived by one single biological replicate (from one biosample) that has been replicated in 4 technical replicates. By hovering on the Replicate nodes, it is possible to see the information of each single replicate.
