Every choice in the [Data search](3---Data-search) and the [Key-Value search](4---Key-Value-search) sections
impacts the visualization of the results at the bottom of the page.

To trigger changes in the submitted query, it is sufficient to change values in the drop-down menus.
In other words, the results table is updated whenever the user can either add or remove a value by clicking on the 
drop-down menu or type/delete text directly in the text field).

The blue top bar allows the user to select three possible tabs:
* SOURCE COUNT: number of items aggregated by origin data source
* DATASET COUNT: number of items aggregated by dataset in which they are stored in our system (the user can process these datasets by using our GMQL engine at: [GenoMetric Query Language interface](http://genomic.elet.polimi.it/gmql-rest/))
* RESULT ITEMS: a description of the found items, each one corresponding to a genomic region data file

### RESULT ITEMS
As an example, using the query
`technique: ['rna-seq'], assembly: ['grch38'], disease: ['thyroid carcinoma']`, the obtained result is:

![result_taresult_table_newble](images/result_table_new.png "result_table_new")

The count of visible items (in the example, 568) is shown in the botton right corner of the page (also visible when one scrolls up). 
In the bottom part of the table the user can select how many rows should be visible in the page. 
The default is 10, other possibilities are 100 and 1000. 
Other pages can be visualized using the left/right arrows.

The Replicated/Aggregated options are available to distinguish between two visualization options.
In both each row refers to one item.
* in the **aggregated view**, in case the item is derived from multiple Replicates/Biosamples/Donors,
some attributes may have multiple values concatenated the pipe "\|" symbol;
* in the **replicated view** there is one row for each different Replicate (and consequently Biosample/Donor) 
contributing to a single item.

The <img src="images/SORT_FIELD_button.png" width="30"> button allows to reorganize the table visualization by selecting/deselecting
fields to be visualized or hidden and by drag-and-dropping the attributes in different places.

For each item, when available, we provide the following fields:

- Extra: clickable link to visualize the complete list of metadata attribute-value pairs available for the item, retrieved from the source or calculated by our system
![one_line_pairs](images/one_line_pairs.png "one_line_pairs")
Note that on the top right corner of the metadata attribute-value pairs view the user can access a search functionality, which operates both on attributes and values
- Source: the consortia or higher program under which the experimental item was produced
- Source ID: the identifier used in the origin data source to uniquely reference the item data 
- Source URI: clickable link to download the item data file from the origin source (or to access the origin Web page, when a link is not available)
![one_line_source](images/one_line_source.png "one_line_source")
- Local URI: clickable link to download the region data file corresponding to the item from our system, when available (otherwise we indicate it is not available with N/A)
![one_line_local](images/one_line_local.png "one_line_local")
- Assembly: reference genome alignment of the item's regions
- Data Type: description of the specific kind of genomic data contained in the items of a dataset (e.g., “peaks”, “copy
number segments”, “gene expression quantification”)
- Technique: the assay used to perform the experiment from which the item is derived (e.g., “Chip-seq”, “Dnase-seq”,
“RRBS”)
- Feature: the specific genomic aspect described by the experiment (e.g., “Copy Number Variation”, “Histone Modification”, “Transcription Factor”)
- Target: the target gene or protein of an epigenomic experiment
- Biosample Type:
- Cell:
- Tissue:
- Disease:
- Healthy:
- Gender:
- Age:
- Ethnicity:
- Dataset: the name of the dataset containing the region data file corresponding to the item in our system, useful to aggregate homogeneous items with common properties
- File Format: the item data file format (e.g., “bed”, “narrowPeak”, “broadPeak”)
- Is Annotation: Boolean value to denote an item containing annotation information (i.e., Is Annotation = true), or an item containing experimental data (i.e., Is Annotation = false) 
- Content type: characterization of the content represented in the region data file corresponding to the listed item
- Platform: platform used for production of raw data files from which the processed data item is derived
- Pipeline: analysis steps used for the production of the processed data item and the file from which it is derived
- Antibody: the antibody used in the experiment
- Source Site:
- Project Name:
- Source Page: link (or more links) to view the page related to the item on the original source


### SOURCE COUNT
This tab shows the number of items aggregated by source name.
Results can be ordered by Source name or Count number of available items.
For the example query, 192 items are available from CISTROME datasets, 123 from ENCODE datasets, 90 from ROADMAP EPIGENOMICS datasets, and 4 from the TADS datasets.

<img src="images/source_count.png" width="500">


### DATASET COUNT
This tab shows the number of items aggregated by dataset name.
Results can be ordered by Dataset name or Count number of available items.
The result for the example query is shown below:

<img src="images/dataset_count.png" width="500">
