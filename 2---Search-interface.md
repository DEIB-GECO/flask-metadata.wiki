The search interface is structured as a table in which rows represent general characteristics or properties of genomic region data files (i.e., the Project under which the file was produced, the Experiment type that was used to perform the sequencing, the Dataset in which files are stored, etc.)
For each of these, there are multiple attributes, which make available several values from selection, through their drop-down lists.
The user can compose desired queries by combining values from all the drop-down menus. Queries retrieve a list of items, i.e., processed region data files.

![search_interface](images/search_interface.png "search_interface")

Note that the interface allows to choose multiple values in one attribute drop-down list (these are considered as alternative). Values chosen over different attributes, instead, are considered as conditions that should coexist in the resulting items.

In the following example, the user is choosing all items that have Data type of either "copy number segment" **or** "exon quantification", **and** that have Assembly "grch38" **and** Gender "male".

![conjunctive_disjunctive](images/conjunctive_disjunctive.png "conjunctive_disjunctive")

As a consequence of the selection, the field **Selected query** is compiled, to show in a single point which values have been selected. In our example this is the composed query:

![selected_query](images/selected_query.png "selected_query")

At the top of the interface there is a **General settings** section
![general_settings](images/general_settings.png "general_settings")
This contains:
* The Synonym functionality: when enabled, this allows to enrich all attributes' drop-down lists with a number of synonyms of the originally available values, to provide a semantically enriched search; this option also impacts the query results shown in the tables
* Predefined queries drop-down: it contains a number of interesting queries that demonstrate the usefulness of our interface. As a special option, the user can also chose the "Clear fields" predefined query which allows to reset the pre-existing selected attribute values and restart with a new query.

Note that when we input a query, e.g., `{ "disease": [ "prostate adenocarcinoma" ], "assembly": [ "grch38" ] }`, the resulting found items are visualized in the result table at the bottom of the page. In the example case, items from three different sources are retrieved (GDC, 4778 items; ENCODE, 41 items; CISTROME, 2 items). 

Note that when we input the query: `{ "cell": [ "imr-90", "imr90", "imr90 fetal lung fibroblast cell line", "imr90 fetal lung fibroblasts cell line" ] }`, we find the same results as if we just input `{ "cell": [ "imr-90"] }` with the Synonym option enabled. This shows the benefit of the enrichment procedure, which uses alternative spellings, wordings, terms to express the same concept.

For more details on the results please refer to [Results table](3---Results-Table) 
