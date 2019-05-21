At the top of the interface there is the **Query utilities** section
![query_utilities](images/query_utilities.png "query_utilities")
that contains:
* Predefined queries drop-down: a number of interesting queries that demonstrate the usefulness of our interface. 
As a special option, the user can also chose the "Clear Fields" predefined query which allows to reset the pre-existing 
selected attribute values and restart with a new query.
* DONWLOAD QUERY button: when pressed, it downloads a query.txt file which contains the json document corresponding to 
the query performed on the system (this corresponds to the string input).
* UPLOAD QUERY button: when pressed, it allows to upload a .txt file which contains a prepared query in the form: `{"gcm":{},"type":"original","kv":{}}` (i.e., the same format as a downloaded query).
When the file is selected in the local file system and "Open" is pressed, the system is automatically updated, by showing the items and statistics corresponding to the new selection. 

When we choose, for example, the Example 1 - disease content from multiple sources, in the **Selected query** field we observe
e.g., `disease: ['prostate adenocarcinoma'], assembly: ['grch38']`, which corresponds to automatic filling of the related 
drop-down fields. 
If the query is downloaded, it corresponds to:
`{"gcm":{"disease":["prostate adenocarcinoma"],"assembly":["grch38"]},"type":"original","kv":{}}`, where:
* _gcm_ contains the query selected in the [Data search](3---Data-search) table (upper part of the interface);
* _type_ corresponds to the radio button choice, possibly 'Original', 'Synonym', or 'Expanded';
* _kv_ contains the query selected in the [Key-Value](4---Key-Value-search) section (below the Data search interface section).

The resulting found items are visualized in the [Results visualization](5---Results-visualization) table at the bottom of the page. 
In the case of Example 1, items from three different sources are retrieved (GDC, 4778 items; ENCODE, 41 items; CISTROME, 2 items). 

