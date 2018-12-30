### Example 1 (i.e., synonyms enrich our search)
Let us suppose we are interested in retrieving data related to the cell line gm12878, on which a chip-seq experiment has been performed. Data should be aligned to reference genome hg19 and the processed data format should be broadpeak.

If we perform the following query
`{ "cell": [ "gm12878", "gm12878 lymphoblastoid cells" ], "assembly": [ "hg19" ], "format": [ "broadpeak" ], "technique": [ "chip-seq" ] }`
we retrieve:

<img src="images/gm12878.png" width="500">

8 items from Encode are stored in the dataset HG19_ENCODE_BROAD_2018_12 and 11 items from Roadmap Epigenomics are stored in the dataset HG19_ROADMAP_EPIGENOMICS_BROAD, as it can be observed in the "DATASET COUNT" tab. Items can be easily browsed from the "RESULT ITEMS" tab. 

Note that equivalent results are achieved if we select:
"cell": [ "gm12878" ]
instead of  "cell": [ "gm12878", "gm12878 lymphoblastoid cells" ], but enabling the "Synonym" option in the "General settings" area at the top of the interface.

Indeed, "gm12878" and "gm12878 lymphoblastoid cells" are stored as synonyms in our knowledge graph therefore it is sufficient to specify one of the two to retrieve items related to both.


### Example 2 (i.e., disease field is standardized)
Let us suppose we are interested in data regarding tissue affected by prostate adenocarcinoma.
In particular we need data aligned with grch38 reference genome.

If we perform the following query
`{ "disease": [ "prostate adenocarcinoma" ], "assembly": [ "grch38" ] }`
we retrieve:

<img src="images/prostate_adenocarcinoma.png" width="500">

2 items from CISTROME are stored in 1 dataset,
41 items from Encode are stored in t2o different datasets,
and 4778 items from GDC (TCGA project) are stored in 7 different datasets, as it can be observed in the "DATASET COUNT" tab. Items can be easily browsed from the "RESULT ITEMS" tab. 

### Example 3 (experimental data with annotation data)
Let us suppose the user is interested in joining exon quantification data with annotations about exons.

By performing the query: `{ "content_type": [ "exon", "exon quantifications" ] }`, the obtained results are:

<img src="images/exon.png" width="500">

168 exon quantification items from ENCODE,
2 exon annotation items from GENCODE and 2 exon annotation items from REFSEQ.

### Example 4 (i.e., towards big data)
Let us suppose the user is interested in analyzing copy number variation and rna binding protein data, in the specific context of adrenal gland tissues.
The query to be performed is:
`{ "tissue": [ "adrenal gland" ], "feature": [ "copy number variation", "rna binding protein" ] }`.
This results is 8 items from ENCODE and a big number of items (960 + 478) from the TCGA and GDC (which includes TCGA in GRCh38 assembly) programs.

### Example 5 (i.e., searching for replicates)
Let us suppose the user is interested in finding items that correspond are combined from four different replicates.
By performing the query:
`{ "tech_replicate_num": [ 4 ] }`
it is possible to find items such as the following:

<img src="images/example5_replicate.png" width="500">

The item ENCFF463ELL is derived by one single biological replicate (from one biosample) which has been replicated in 4 technical replicates. By hovering on the Replicate nodes it is possible to see the information of each single replicate.

