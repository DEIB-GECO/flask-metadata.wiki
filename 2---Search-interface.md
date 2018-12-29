The search interface is structured as a table in which rows represent general characteristics or properties of genomic region data files (i.e., the Project under which the file was produced, the Experiment type that was used to perform the sequencing, the Dataset in which files are stored, etc.)
For each of these, there are multiple attributes, which make available several values from selection, through their drop-down lists.
The user can compose desired queries by combining values from all the drop-down menus. Queries retrieve a list of items, i.e., processed region data files.

![search_interface](images/search_interface.png "search_interface")

Note that queries are disjunctive over the possible values on a single attribute and they are conjunctive over different attributes.

![conjunctive_disjunctive](images/conjunctive_disjunctive.png "conjunctive_disjunctive"). In the following example, the user is choosing all items that have Data type of either "copy number segment" **or** "exon quantification", **and** that have Assembly "grch38" **and** of Gender "male".

- Selected query field (to show in a single point which values have been selected)

![selected_query](images/selected_query.png "selected_query")

- functionality: Example queries (predefined) --> be patient. Results take some seconds ...

![search_board_predefined](images/search_board_predefined.png "search_board_predefined")

![search_board_predefined_2](images/search_board_predefined_2.png "search_board_predefined_2")

<a href="search_board_predefined_3">
<img src="images/search_board_predefined_3.png" align="center" height="200" width="100">
</a>

- functionality: Synonym (upper right corner) --> the synonyms is controlling both the available values in the attributes drop-downs and also impacts the query results shown in the tables...

![enable_synonym](images/enable_synonym.png "enable_synonym")

Example of query with and without synonyms, compare counts. and different sources involved


