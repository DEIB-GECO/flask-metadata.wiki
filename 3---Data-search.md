The **Data search** section serves as a primary tool for querying of the repository.
It is based on the choice of a restricted number of attributes which are considered relevant for many genomic sources and
are present in most of them (sometimes just for specific data types, e.g., 'Target' and 'Antibody' are only available in Chip-seq data).

We allow to set three different levels of semantic enrichment:
* Original: searches using metadata unchanged from the original data sources;
* Synonym: searches using original metadata plus ontological terms and synonyms related to it;
* Expanded: searches using original metadata, ontological terms, and their hypernyms and hyponyms.

![data_search](images/data_search.png "data_search")

The field **Selected query** is dynamically compiled to show in a single point which values have 
been selected in the table below. 

The search can be performed in a table which contains general characteristics or 
properties of genomic region data files.
It is organized in four parts:
* **Management**: contains information on the organizations/projects which are behind the production of each experiment.
* **Extraction**: encapsulates information useful to retrieve items which are homogeneous for data analysis.
* **Biology**:  describes the biological process observed in the experiment, in particular the sample
being sequenced (derived from a tissue or a cell culture) and its preparation, including its donor.
* **Technology**: includes the technological process and features analyzed in the experiment.

For each part, multiple attributes are included, making available several values that can be selected through drop-down menus.
At the side of each possible value we report the number of items available in the repository with such value.

The user can compose desired queries by combining values from all the drop-down menus. 
Note that the special value N/D indicates null values 
(i.e., it enables to select items that do not feature that particular attribute).
Queries retrieve a list of items, which are processed region data files.

![data_search_table](images/data_search_table.png "data_search_table")

The advanced semantic enrichment options (Synonym and Expanded) are applied only to some 
of the attributes in the shown table. These have been annotated using specialized ontologies.
Precisely, we currently support enrichment on: Content type, Platform, Tissue, Cell/Cell line, Disease, Ethnicity, Species, Technique, Feature, and Target.

The interface allows to choose multiple values in one attribute drop-down list at the same time
(these are considered as alternative). Values chosen over different attributes, instead, 
are considered as conditions that should coexist in the resulting items.

In the following example, the user is choosing all items that have Data type of either 
"copy number segment" **or** "exon quantification", **and** that have Assembly "grch38" 
**and** Tissue "kidney".

<img src="images/conjunctive_disjunctive_new.png" width="200">

In this example the composed query is displayed as **Selected query** as follows:

![selected_query_new](images/selected_query_new.png "selected_query_new")

The age field needs particular attention as it works in a different way with respect to the others.

![age_field](images/age_field.png "age_field")

The user can specify a minimum age value, a maximum age value, and a temporal unit. 
The N/D flag can be checked to include items where the age is not defined. 
When the parameters are set, APPLY must be pressed to make the selection effective. 
As a default, Min.age and Max.age contain the minimum and maximum ages available in the selected result items. 
If non-valid boundaries are inserted (e.g., Min.age lower than default or Max.age higher than default), 
the query automatically selects the default boundaries. 
CLEAR resets the filter on age and deletes it from the current query.

#### Synonym search
Note that when we input the query `cell: [ 'imr-90']` using the 'Synonym' option, 
we find the same results as if we input 
`cell: ['imr-90','imr90','imr90 fetal lung fibroblast cell line','imr90 fetal lung fibroblasts cell line']`
using the 'Original' option. 
This simple case shows the benefit of the enrichment procedure, which uses alternative spellings, 
wordings, terms to express the same concept.

#### Expanded search
Note that when we input the query `tissue: ['uterus']` using the 'Expanded', we find 16,851 items.
To obtain the same set of items using the 'Original' option, which are the same results as if we input
`tissue: ['uterus', 'uterus nos', 'corpus uteri', 'cervix uteri', 'cervical', 'cervix', 'endometrium', 'endometrial']`
using the 'Original' option.
