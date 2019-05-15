The **Data search** section allows to set three different level of semantic enrichment.
The three possible options are:
* Original: searches using metadata unchanged from the original data sources;
* Synonym: searches using original metadata and ontological term and synonyms related to it;
* Expanded: searches using original metadata, ontological terms, and their hypernyms and hyponyms.

![data_search](images/data_search.png "data_search")

The field **Selected query** is dynamically compiled to show in a single point which values have 
been selected in the table below. 

The search is performed in a table which contains general characteristics or 
properties of genomic region data files.
It is organized in four parts:
* Management: contains information on the organizations/projects which are behind the production of each experiment.
* Extraction: encapsulates information useful to retrieve items which are homogeneous for data analysis.
* Biology:  describes the biological process observed in the experiment, in particular the sample
being sequenced (derived from a tissue or a cell culture) and its preparation, including its donor.
* Technology: includes the technological process and features analyzed in the experiment.

For each part, multiple attributes are included, making available several values that can be selected through drop-down menus.
The user can compose desired queries by combining values from all the drop-down menus. 
Note that, in all drop-down menus, the special value N/D indicates null values 
(i.e., it enables to select items that do not feature that particular attribute).
Queries retrieve a list of items, i.e., processed region data files.

![data_search_table](images/data_search_table.png "data_search_table")

Note that the interface allows to choose multiple values in one attribute drop-down list 
(these are considered as alternative). Values chosen over different attributes, instead, 
are considered as conditions that should coexist in the resulting items.

In the following example, the user is choosing all items that have Data type of either 
"copy number segment" **or** "exon quantification", **and** that have Assembly "grch38" 
**and** Tissue "kidney".

![conjunctive_disjunctive_new](images/conjunctive_disjunctive_new.png "conjunctive_disjunctive_new")

In this example the composed query is displayed as **Selected query** as follows:

![selected_query_new](images/selected_query_new.png "selected_query_new")

The age field needs particular attention as it works in a different way with respect to the others.

![age_field](images/age_field.png "age_field")

Specify a minimum age value, a maximum age value, and a temporal unit. 
Check N/D flag to include items where the age is not defined. 
Press APPLY to make the selection effective. 
As a default, Min.age and Max.age contain the minimum and maximum ages available in the selected result items. 
If non-valid boundaries are inserted (e.g., Min.age lower than default or Max.age higher than default), 
the query automatically selects the default boundaries. 
CLEAR resets the filter on age and deletes it from the current query.

####Synonym search
Note that when we input the query: `{"cell":["imr-90","imr90","imr90 fetal lung fibroblast cell line","imr90 fetal lung fibroblasts cell line"]}`, 
we find the same results as if we just input `{ "cell": [ "imr-90"] }` with the Synonym option enabled. 
This shows the benefit of the enrichment procedure, which uses alternative spellings, wordings, terms to express the same concept.
...

####Expanded search
...
