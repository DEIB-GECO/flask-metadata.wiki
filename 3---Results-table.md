Each time the choice for attribute values is changed in the search interface (i.e., either a value is added or removed, in any of the available dropdowns) the results table is updated.

As an example, when the following query is input:

`{ "cell": [ "hmec", "imr-90", "imr90", "imr90 fetal lung fibroblast cell line", "imr90 fetal lung fibroblasts cell line" ] }`

the result is:

![result_table](images/result_table.png "result_table")

The overall count (e.g., 409) is shown in the top left corner of the table and in the status bar. In the bottom part of the table the user can select how many rows 

The blue top bar allows to select three possible tabs:
* Result Items: a description of the found items, each corresponding to a genomic region data file;
* Source Count: number of items aggregated by origin data source;
* Dataset Count: number of items aggregated by datasets in which they are stored in our system (the user can perform queries on these items by using our query engine at: [GenoMetric Query Language interface](http://genomic.elet.polimi.it/gmql-rest/))

### Result Items
Note that for performance and readability reasons only up to 1000 items are shown at time in the table

- Graph
- Extra
- Source ID
- Content type
- Platform
- Pipeline
Source URI
- Local URI
- Dataset

For each row, linkable elements: (if they are available)
- extra information (pairs) --> search functionality both on keys and values
- graph view 
- sourceURL link
- localURL link
![result_table](images/result_table.png "result_table")

![one_line_graph](images/one_line_graph.png "one_line_graph")

![one_line_pairs](images/one_line_pairs.png "one_line_pairs")

![one_line_local](images/one_line_local.png "one_line_local")

![one_line_source](images/one_line_source.png "one_line_source")

### Dataset Count
![dataset_count](images/dataset_count.png "dataset_count")

### Source Count
![source_count](images/source_count.png "source_count")

