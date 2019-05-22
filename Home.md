The Repository Viewer is an integrated metadata-based semantic search server for genomic datasets.
Welcome to the Wiki Page of our project!

The interface structure is explained in the following picture:

![screencapture_red](images/screencapture_red.png "screencapture_red")

* A. jddjd
* B. dkdkdk
* C. kkd
* D. jdj
 


The search server interface is composed by modules, described in the following pages:
1. [Top menu bar](1---Top-menu-bar)
1. [Query utilities](2---Query-utilities)
1. [Data search](3---Data-search)
1. [Key-value search](4---Key-Value-search)
1. [Results visualization](5---Results-visualization)

The most critical aspect of the interface is the interplay between the [Data search](3---Data-search), 
the [Key-value search](4---Key-Value-search), and the [Results visualization](5---Results-visualization) parts.

In the upper part (Data search) we provide the search functionality over structured data. 
We display well-curated attributes, whose content can be set on three levels: 
the original one, 
the one containing synonyms and alternative syntax, 
and the one with ontological expansion.
Below, in the Key-Value search part, we provide the possibility to search using key-value metadata, 
as it was retrieved from original sources.
The two parts can be used independently from each other or together to produce articulated interplays.
At the bottom (Results visualization) we show the results of the input queries. 

Search results can be exploited using the procedures described in the [Use results](6---Use-results) page.

A number of interesting queries are described in the [Example queries](7---Example-queries) page and made available in the interface in the drop-down menu "Predefined queries".

All services used in the interface are implemented using our [Repo-Viewer RESTful API](http://geco.deib.polimi.it/repo-viewer/api).

### Website's browser compatibility
| OS Version | Chrome | Firefox | Microsoft Edge | Safari |
| --- | --- | --- | --- | --- |
| Linux	CentOS 7 |	71.0.3578.98 |	64.0 |	n/a |	n/a |
| MacOS	HighSierra |	71.0.3578.98 | 64.0 |	n/a |	12.0.2 |
| Windows 10 |	71.0.3578.98 |	64.0 |	not tested |	n/a |

Note that IE11 and Safari 9 are supported only with polyfill, while IE9 / IE10 are not supported.
