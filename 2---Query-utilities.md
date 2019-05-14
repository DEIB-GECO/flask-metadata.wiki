At the top of the interface there is the **Query utilities** section
![general_settings](images/general_settings.png "general_settings")
This contains:
* Predefined queries drop-down: a number of interesting queries that demonstrate the usefulness of our interface. 
As a special option, the user can also chose the "Clear fields" predefined query which allows to reset the pre-existing 
selected attribute values and restart with a new query.
* DONWLOAD QUERY button: when pressed, it downloads a query.txt file which contains the json document corresponding to 
the query performed on the system (this corresponds to the string input).
* UPLOAD QUERY button: when pressed, it allows to upload a .txt file which contains a prepared query in the form: `{"gcm":{},"type":"original","kv":{}}`.
When the file is selected in the local file system and "Open" is pressed, the system is automatically updated, by showing the items and statistics corresponding to the new selection. 

When we input a query, e.g., `{"disease":["prostate adenocarcinoma"],"assembly":["grch38"]}`, 
the resulting found items are visualized in the result table at the bottom of the page. 
In the example case, items from three different sources are retrieved (GDC, 4778 items; ENCODE, 41 items; CISTROME, 2 items). 

Note that when we input the query: `{"cell":["imr-90","imr90","imr90 fetal lung fibroblast cell line","imr90 fetal lung fibroblasts cell line"]}`, 
we find the same results as if we just input `{ "cell": [ "imr-90"] }` with the Synonym option enabled. 
This shows the benefit of the enrichment procedure, which uses alternative spellings, wordings, terms to express the same concept.
