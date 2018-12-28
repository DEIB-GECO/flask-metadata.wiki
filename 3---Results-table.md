Each time the choice for attribute values is changed in the search interface (i.e., either a value is added or removed, in any of the available dropdowns) the results table is updated.

As an example, when the following query is input:

`{ "cell": [ "hmec", "imr-90", "imr90", "imr90 fetal lung fibroblast cell line", "imr90 fetal lung fibroblasts cell line" ] }`

the result is:

![result_table](images/result_table.png "result_table")

The overall count (e.g., 409) is shown in the top left corner of the table and in the status bar. In the bottom part of the table the user can select how many rows should be visible in the page. Other pages can be visualized using the left/right arrows.

The blue top bar allows to select three possible tabs:
* Result Items: a description of the found items, each corresponding to a genomic region data file;
* Source Count: number of items aggregated by origin data source;
* Dataset Count: number of items aggregated by datasets in which they are stored in our system (the user can perform queries on these items by using our query engine at: [GenoMetric Query Language interface](http://genomic.elet.polimi.it/gmql-rest/))

### Result Items
Note that for performance and readability reasons only up to 1000 items are shown at time in the table. 
For each item, when available, we provide the following fields:
- Graph: clickable link to visualize a Neo4J graph-based representation of the item's information
![one_line_graph](images/one_line_graph.png "one_line_graph")
- Extra: clickable link to visualize the complete list of metadata attribute-value pairs available for the items, retrieved from the source or calculated by our system
![one_line_pairs](images/one_line_pairs.png "one_line_pairs")
Note that on the top right corner the user can access a search functionality which operates both on attributes and values
- Source ID: the identifier used in the origin data source to uniquely reference the data item
- Content type: characterization of the content represented in the region data file corresponding to the listed item
- Platform: platform used for production of raw data files from which the processed item is derived
- Pipeline: analysis steps used for the production of the processed items and the files from which it is derived
- Source URI: clickable link to download files from the origin source (or to access the origin web page, when a link is not available)

- Local URI
- Dataset
- Data Type
- File Format
- Assembly
- Is Annotation
- Technique
- Feature
- Target
- Antibody

For each row, linkable elements: (if they are available)








![one_line_local](images/one_line_local.png "one_line_local")

![one_line_source](images/one_line_source.png "one_line_source")

### Dataset Count
![dataset_count](images/dataset_count.png "dataset_count")

### Source Count
![source_count](images/source_count.png "source_count")

