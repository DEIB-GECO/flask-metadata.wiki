Each time the choice for attribute values is changed in the search interface (i.e., either a value is added or removed, in any of the available dropdowns) the results table is updated.

As an example, when the following query is input:

`{ "cell": [ "hmec", "imr-90", "imr90", "imr90 fetal lung fibroblast cell line", "imr90 fetal lung fibroblasts cell line" ] }`

the result is:

![result_table](images/result_table.png "result_table")

- overall count shown at the bottom (242920 items found) --> status bar
- for performance and readability reasons only up to 1000 items are shown at time in the table
- possible tabs: TABLE, DATASET COUNT, SOURCE COUNT
- TABLE description
- DATASET COUNT description
- SOURCE COUNT description


For each row, linkable elements: (if they are available)
- extra information (pairs) --> search functionality both on keys and values
- graph view 
- sourceURL link
- localURL link