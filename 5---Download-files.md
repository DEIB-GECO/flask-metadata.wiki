Region data files can be downloaded individually from the interface by using: 

* Source URI: clickable link to download the region data file corresponding to the selected item from the origin source (or to access the origin Web page, when a link is not available)
![one_line_source](images/one_line_source.png "one_line_source")
* Local URI: clickable link to download the region data file corresponding to the selected item from our system, when available 
![one_line_local](images/one_line_local.png "one_line_local")

Alternatively, we provide a functionality to download multiple files together in a programmatic way.
![download_button](images/download_button.png "download_button")

In the RESULT ITEMS tab of the results table, a DOWNLOAD button is available in the right upper corner. When pressed, the following window is shown:

<a href="download_function">
<img src="images/download_function.png" align="center" height="200" width="380">
</a>

By clicking on the DOWNLOAD button in the window left bottom corner, the user can download a files.txt file that contains the URLs to download the region data files selected by the performed query. 
The URLs correspond to endpoints of our local system. For specific sources (e.g., Cistrome) these are not available yet; therefore, for those files we do not provide any link.

Please be patient, since queries with many results can correspond to longer waiting download times.

A bash command such as:
`xargs -L 1 curl -J -O -L < files.txt`
can then be used to download all the region data files on the user machine.
