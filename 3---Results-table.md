Each time the choice for attribute values is changed in the search interface (i.e., either a value is added or removed in any of the available dropdowns) the results table is updated.

As an example, when the following query is input:

`{ "cell": [ "imr-90", "imr90", "imr90 fetal lung fibroblast cell line", "imr90 fetal lung fibroblasts cell line" ] }`

the result is:

![result_table](images/result_table.png "result_table")

The count of visible items (in the example, 409) is shown in the top left corner of the table. 
In the bottom part of the table the user can select how many rows should be visible in the page. Other pages can be visualized using the left/right arrows.
For performance and readability reasons, only up to 1000 items at most are shown at time in the table. Therefore, in the status bar (bottom of the page) we instead show the total number of retrieved items (in this case, 409, but in general it can be higher than 1000).

The blue top bar allows the user to select three possible tabs:
* RESULT ITEMS: a description of the found items, each corresponding to a genomic region data file
* SOURCE COUNT: number of items aggregated by origin data source
* DATASET COUNT: number of items aggregated by dataset in which they are stored in our system (the user can process these datasets by using our GMQL engine at: [GenoMetric Query Language interface](http://genomic.elet.polimi.it/gmql-rest/))

### RESULT ITEMS
Note that for performance and readability reasons only up to 1000 items at most are shown at time in the table. 
For each item, when available, we provide the following fields:
- Graph: clickable link to visualize a Neo4J graph-based representation of the item's information, described in the page [Graph view](4---Graph-view)
![one_line_graph](images/one_line_graph.png "one_line_graph")
- Extra: clickable link to visualize the complete list of metadata attribute-value pairs available for the item, retrieved from the source or calculated by our system
![one_line_pairs](images/one_line_pairs.png "one_line_pairs")
Note that on the top right corner of the metadata attribute-value pairs view the user can access a search functionality, which operates both on attributes and values
- Source ID: the identifier used in the origin data source to uniquely reference the item data 
- Content type: characterization of the content represented in the region data file corresponding to the listed item
- Platform: platform used for production of raw data files from which the processed data item is derived
- Pipeline: analysis steps used for the production of the processed data item and the file from which it is derived
- Source URI: clickable link to download the item data file from the origin source (or to access the origin Web page, when a link is not available)
![one_line_source](images/one_line_source.png "one_line_source")
- Local URI: clickable link to download the region data file corresponding to the item from our system, when available (otherwise we indicate it is not available with N/A)
![one_line_local](images/one_line_local.png "one_line_local")
- Dataset: the name of the dataset containing the region data file corresponding to the item in our system, useful to aggregate homogeneous items with common properties
- Data Type: description of the specific kind of genomic data contained in the items of a dataset (e.g., “peaks”, “copy
number segments”, “gene expression quantification”)
- File Format: the item data file format (e.g., “bed”, “narrowPeak”, “broadPeak”)
- Assembly: reference genome alignment of the item's regions
- Is Annotation: Boolean value to denote an item containing annotation information (i.e., Is Annotation = true), or an item containing experimental data (i.e., Is Annotation = false) 
- Technique: the assay used to perform the experiment from which the item is derived (e.g., “Chip-seq”, “Dnase-seq”,
“RRBS”)
- Feature: the specific genomic aspect described by the experiment (e.g., “Copy Number Variation”, “Histone Modification”, “Transcription Factor”)
- Target: the target gene or protein of an epigenomic experiment
- Antibody: the antibody used in the experiment

### SOURCE COUNT
This tab shows the number of items aggregated by source name.
Results can be ordered by Source name or Count number of available items.
For the example query, 192 items are available from CISTROME datasets, 123 from ENCODE datasets, 90 from ROADMAP EPIGENOMICS datasets, and 4 from the TADS datasets.

<a href="source_count">
<img src="images/source_count.png" align="center" height="250" width="500">
</a>

### DATASET COUNT
This tab shows the number of items aggregated by dataset name.
Results can be ordered by Dataset name or Count number of available items.
The result for the example query is shown below:

![dataset_count](images/dataset_count.png "dataset_count")

![dataset_count_prova](images/dataset_count_prova.png "dataset_count_prova")

![dataset_count_prova2](images/dataset_count_prova2.png "dataset_count_prova2")