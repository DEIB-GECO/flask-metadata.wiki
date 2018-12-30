### Example 1
If we perform the following query
`{ "cell": [ "gm12878", "gm12878 lymphoblastoid cells" ], "assembly": [ "hg19" ], "format": [ "broadpeak" ], "technique": [ "chip-seq" ] }`
we retrieve:

![gm12878](images/gm12878.png "gm12878")

<img src="images/gm12878.png" width="500">
8 items from the dataset HG19_ENCODE_BROAD_2018_12
11 items from the dataset HG19_ROADMAP_EPIGENOMICS_BROAD
which can be easily browsed from the "RESULT ITEMS" tab. 

Note that equivalent results are achieved if we select:
"cell": [ "gm12878" ]
instead of  "cell": [ "gm12878", "gm12878 lymphoblastoid cells" ], but enabling the "Synonym" option in the "General settings" area at the top of the interface.

Indeed, "gm12878" and "gm12878 lymphoblastoid cells" are stored as synonyms in our knowledge graph therefore it is sufficient to specify one of the two to retrieve items related to both.

