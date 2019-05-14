The **Key-value search** section, just below the Data search section allows searching data without a clear knowledge
of the attribute names and data content. We provide it to the user who wishes to explore the original data in its entirety.
  
![key_value_search](images/key_value_search.png "key_value_search")
  
As a first choice, the user should select between:
* **Key**-based search: free text search over all attributes, including original metadata and GCM fields.
* **Value**-based search: free text search over all values, including original metadata and GCM field values.

In the Search text field the user inputs the string to be searched among all original metadata.

In both Key and Value scenarios, the search can be performed choosing among two modes:
* Exact match: allows to search strings (keys or values) that start as the input string and end as the input string.
* Non-exact match: allows to search strings (keys or values) that contain the input string.

Note that also spaces, punctuation and underscores are considered, both as first and last characters 
(for example '_', a common character used as separator of words in keys, and '__', used as separators of groups in keys).
In both modes, we allow the use of a special character: **%**.
When used, this character has the meaning of "any character" for "any length". For example, if we search 
`tissue%type` with _non-exact match_ mode, we can retrieve these matching keys:

<img src="images/modulo_search.png" width="750">

Note that the user may intend to search exactly the symbol '%', for example contained in URLs or percentage 
levels specifications (e.g., 90-99%). In such case, the symbol needes to be escaped with a backslash, i.e., \%.

#### Key-search results
When a _non-exact_ key-search is performed using the string 'disease', we retrieve all key-value metadata pairs in which 
the key contains such string.
In this example, the **Genomic Conceptual Model** section shows the following results:

![key_search_gcm](images/key_search_gcm.png "key_search_gcm")

Note that this is an informative table, listing the resulting keys that can be found in the Genomic Conceptual Model. 
These attributes should be queried using the upper part of the interface, i.e., the [Data search](3---Data-search) section.
As a further information we indicate the number of distinct values available for that attribute and list the first random ten.

The **Original key-value pairs** section shows the following results:

![key_search_original](images/key_search_original.png "key_search_original")

We only show the first 5 results, while from the interface it is possible to visualize all 38 by choosing 
'All' in the 'Rows per page:' option at the bottom of the table.
For each key we indicate the number of distinct values available for that key. The user can visualize and select values of interest by 
clicking on <img src="images/values_button.png" width="30">.
As an example, we show the result of clicking on the values related to the key `biospecimen__admin__disease_code`.

![key_search_original_values](images/key_search_original_values.png "key_search_original_values")

In the example, we have selected as possible values `chol` and `kich` (respectively, Cholangiocarcinoma 
and Kidney Chromophobe).
To make the choice effective, we press <img src="images/APPLY_button.png" width="30">.
In case the choice need to be reset, we press <img src="images/CANCEL_button.png" width="30">.
Note that, when a key-search is running with a specific string, until either the APPLY or the CANCEL buttons 
are clicked, all other search options (specifically the upper Data search part and the key-value search bar) are disabled.
This is to prevent reaching inconsistencies in the shown results shown.
 
##### Value-search results
Value-search works in a very similar way as the key-search. In both Genomic Conceptual Model part and the Original 
key-value pairs we show all key-value pairs in which the value contains (in _exact_ or _non-exact_ match mode)
the input string.

When a _non-exact_ key-search is performed using the string 'disease', we retrieve all key-value metadata pairs in which 
the key contains such string.
In this example, the **Genomic Conceptual Model** section shows the following results:

![key_search_gcm](images/key_search_gcm.png "key_search_gcm")

Note that this is an informative table, listing the resulting keys that can be found in the Genomic Conceptual Model. 
These attributes should be queried using the upper part of the interface, i.e., the [Data search](3---Data-search) section.
As a further information we indicate the number of distinct values available for that attribute and list the first random ten.

The **Original key-value pairs** section shows the following results:

![key_search_original](images/key_search_original.png "key_search_original")

We only show the first 5 results, while from the interface it is possible to visualize all 38 by choosing 
'All' in the 'Rows per page:' option at the bottom of the table.
For each key we indicate the number of distinct values available for that key. The user can visualize and select values of interest by 
clicking on <img src="images/values_button.png" width="30">.
As an example, we show the result of clicking on the values related to the key `biospecimen__admin__disease_code`.

![key_search_original_values](images/key_search_original_values.png "key_search_original_values")

In the example, we have selected as possible values `chol` and `kich` (respectively, Cholangiocarcinoma 
and Kidney Chromophobe).
To make the choice effective, we press <img src="images/APPLY_button.png" width="30">.
In case the choice need to be reset, we press <img src="images/CANCEL_button.png" width="30">.
Note that, when a key-search is running with a specific string, until either the APPLY or the CANCEL buttons 
are clicked, all other search options (specifically the upper Data search part and the key-value search bar) are disabled.
 












Interaction with previous searches (DELETE KV)

In the following example, the user is choosing all items that have Data type of either "copy number segment" **or** "exon quantification", **and** that have Assembly "grch38" **and** Gender "male".

![conjunctive_disjunctive](images/conjunctive_disjunctive.png "conjunctive_disjunctive")

As a consequence of the selection, the field **Selected query** is compiled, to show in a single point which values have been selected. In our example this is the composed query:

![selected_query](images/selected_query.png "selected_query")



