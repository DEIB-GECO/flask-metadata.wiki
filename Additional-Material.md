### **API**
All services used in the interface are implemented using our [GenoSurf RESTful API](http://geco.deib.polimi.it/genosurf/api).

***
### **API usage: Jupyter Notebooks applications**
We provide simple examples to exploit the GenoSurf APIs in our [Jupyter Notebooks](https://github.com/DEIB-GECO/flask-metadata/tree/master/examples).
Practical questions can be answered, for example: “Get items from same biological sample aligned to different assemblies” or “Get items of same patient with different tissue health conditions”.
Results can be further employed for data analysis as they are in the form of Python DataFrames.

***
### **Integration pipeline**
If you are interested in our data integration pipeline, which builds the database that feeds GenoSurf, please refer to the [Metadata-Manager](https://github.com/DEIB-GECO/Metadata-Manager/) GitHub project.

***
### **GenoMetric Query Language**
In the [GeCo group](http://www.bioinformatics.deib.polimi.it/geco/?home), we previously proposed a paradigm shift in genomic data management, based on the Genomic Data Model (GDM, [paper](https://www.ncbi.nlm.nih.gov/pubmed/27637471)) for mediating existing data formats and on the GenoMetric Query Language (GMQL, [paper](https://academic.oup.com/bioinformatics/article/31/12/1881/213797)) for supporting, at a high level of abstraction, data extraction and the most common data-driven computations required by tertiary data analysis of Next Generation Sequencing datasets. In this recent [paper](https://academic.oup.com/bioinformatics/article/35/5/729/5067860), we present a new GMQL-based system with enhanced accessibility, portability, scalability and performance. The interface is available for use at [GMQL](http://gmql.eu/gmql-rest/). 
GenoSurf works is strictly coupled with GMQL: all queries on GenoSurf return a select query which can be used directly on GMQL interface to perform tertiary analysis queries on that genomic dataset.

***
### **Track changes and DB dumps**
The [Changelog](https://github.com/DEIB-GECO/Metadata-Manager/wiki/Changelog) page collects relevant changes concerning the content of the metadata database produced as a result of Metadata-Manager project, which is queried by GenoSurf.
Complete dumps of the database can be found [here](http://geco.deib.polimi.it/dump-genosurf/).

***
### **Video tutorials**
If you wish to see the video tutorials of the interface, please visit the [GenoSurf Youtube Playlist](https://www.youtube.com/watch?v=cjH0oXu3iyo&list=PLfWxoOMC6swIJ2Fzd9qQR-PVYfaP3C501). Alternatively, you can choose among these YouTube links:
* [Simple Data Search](https://www.youtube.com/watch?v=cjH0oXu3iyo&list=PLfWxoOMC6swIJ2Fzd9qQR-PVYfaP3C501&index=1)
* [Query Utilities](https://www.youtube.com/watch?v=utBTrarjDvM&list=PLfWxoOMC6swIJ2Fzd9qQR-PVYfaP3C501&index=3)
* [Using the Semantic Options](https://www.youtube.com/watch?v=1AySSLp4Ie4&list=PLfWxoOMC6swIJ2Fzd9qQR-PVYfaP3C501&index=5)
* [Key-value Search](https://www.youtube.com/watch?v=xOoiH_dTjBE&list=PLfWxoOMC6swIJ2Fzd9qQR-PVYfaP3C501&index=7)
* [Combine Data and Key-value Search Results](https://www.youtube.com/watch?v=sqfmzxNS1kQ&list=PLfWxoOMC6swIJ2Fzd9qQR-PVYfaP3C501&index=9)
* [Combine Query Conditions](https://www.youtube.com/watch?v=_Od2GV45p14&list=PLfWxoOMC6swIJ2Fzd9qQR-PVYfaP3C501&index=11)
* [Get Cancer Data Divided by Patient](https://www.youtube.com/watch?v=bzuGblTZKJU&list=PLfWxoOMC6swIJ2Fzd9qQR-PVYfaP3C501&index=13)
* [Use GenoSurf Results in GMQL](https://www.youtube.com/watch?v=JH_Lh5qRPJQ&list=PLfWxoOMC6swIJ2Fzd9qQR-PVYfaP3C501&index=15)

***
### **Website's browser compatibility**
| OS Version | Chrome | Firefox | Microsoft Edge | Safari | Opera |
| --- | --- | --- | --- | --- |  --- |
| Linux	CentOS 7 | 74.0.3729.169 | 67.0 | n/a | n/a | not tested |
| MacOS	Mojave | 74.0.3729.169 | 67.0 | n/a | 12.1.1 | 60.0.3255.160 |
| Windows 10 | 74.0.3729.169 | 67.0 | not compatible (up to 18) | n/a | not tested |

Note that IE11 and Safari 9 are supported only with polyfill, while IE9 / IE10 are not supported.

Please be aware that the data repository and interface are undergoing continuous improvements and new data ingestion. Therefore the documentation hereby provided may at times provide outdated information, counts or figures. We apologize in advance for such misalignments, which in any case should not compromise the clarity of this introductory guide.

