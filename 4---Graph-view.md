For each item we provide the visualization of its information in a graph-based form.
![graph0](images/graph0.png "graph0")
The Item is a node which is related to other nodes, containing its information about the Biosample, the Donor, the Experiment Type, the Dataset where it is stored, the experimental Case, and the Project.
By hovering on nodes the used can read the specific properties which appear in the upper part of the window. For example in the figure below, the user was hovering on the Donor node.
![graph3](images/graph3.png "graph3")

Nodes are mobile and can be moved by the user with drag-and-drop, in case information is not readable in a complete way.

The reset button 
<a href="reset">
<img src="images/reset.png" align="center" height="50" width="50">
</a>

allows to re-base the graph by moving it to the center of the page and visualize all the nodes inside the visible space.

In some cases, the Item is connected to Replicates, belonging to different Biosamples.
![graph2](images/graph2.png "graph2")

If the user wishes to visualize information about controlled terms (from biomedical ontologies) which are associated to properties contained in the nodes, the Vocabulary option (upper right corner of the page) can be enabled. In the specific example we are analyzing, the result is the following:

![graph2-syn](images/graph2-syn.png "graph2-syn")

Note that the Donor property "ethnicity" has been enriched with information coming from a Vocabulary term, which has many **Synonyms**, comes from an **Ontology**, and is related to an equivalent concept in another ontology (**XRef**). Also the property "species" is enriched by additional information, and the Biosample "cell" as well.
The user can hover on the nodes to find out which specific controlled terms have been added.

Replicates may be many for each Biosample, like in the case below:
![graph1](images/graph1.png "graph1")










- screenshot 1: simple 1 item for each direction
- hovering on nodes/relationships to show the label (in the upper part)
- functionality: Vocabulary
- screenshot 2: with  some vocabulary and synonyms

- interesting cases for data exploration
- screenshot: single donor, single bs, two replicates
- screenshot: two donor, two bs, two replicates