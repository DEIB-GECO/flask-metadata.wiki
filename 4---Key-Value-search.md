The **Key-value search** section, just below the Data search section allows searching data without a clear knowledge
of the attribute names and data content. We provide it to the user who wishes to explore the original data in its entirety.
  
![key_value_search](images/key_value_search.png "key_value_search")
  
As a first choice, the user should select between:
* **Key**-based search: free text search over all attributes, including original metadata and GCM fields.
* **Value**-based search: free text search over all values, including original metadata and GCM field values.

In the Search text field the user inputs the string to be searched among all original metadata.

In both Key and Value scenarios, the search can be performed choosing among two modes:
* Exact match: the search is based on equality between the keys/values and the input string.
* Non-exact match: the search is performed by checking the keys/values which contain the input string.

Note that also spaces, punctuation and underscores are considered, both as first and last characters (for example _, a common character used as separator of words in the keys).
In both modes, we allow the use of a special character: **%**.
When used, this character has the meaning of "any character" for "any length". For example, if we search 
`tissue%type` with _non-exact match_ mode, we can retrieve these matching keys:

![modulo_search](images/modulo_search.png "modulo_search")




In the following example, the user is choosing all items that have Data type of either "copy number segment" **or** "exon quantification", **and** that have Assembly "grch38" **and** Gender "male".

![conjunctive_disjunctive](images/conjunctive_disjunctive.png "conjunctive_disjunctive")

As a consequence of the selection, the field **Selected query** is compiled, to show in a single point which values have been selected. In our example this is the composed query:

![selected_query](images/selected_query.png "selected_query")

Key-search results

Value-search results

CANCEL
APPLY 
All other interaction are disabled (to avoid inconsistent results shown)

Interaction with previous searches (DELETE KV)




