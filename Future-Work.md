## Future Work
### Tentative priorities
1. Interoperability Plugfest. See separate [Sprint Repository](https://github.com/opengeospatial/OGCAPI-EDR-Sprint2)

2. Interoperability and consistency with OGC API Records for metadata for datasets/distributions/service endpoints

3. Progress CoverageJSON in WCS SWG

4. Incremental improvements, such as POST for coordinates, stored queries, etc

5. [1st order stats and thresholding from collections/ensembles](https://github.com/opengeospatial/Environmental-Data-Retrieval-API/wiki/Future-work:-1st-order-stats-and-thresholding-from-collections-ensembles)

6. Asynchronous approaches

7. Security

8. Interoperability and consistency with WPS



### Coverage JSON

Coverage JSON was devised at Reading University, UK, several years ago. To make it a formal OGC standard is now a work item in the newly re-chartered Web Coverage Service Standard Working Group. 

The original specification adopted a single dimension array implementation to represent multiple dimensional arrays, of size n x m x .... A client can readily access the array multidimensionally for processing and display. This approach was adopted because of the use of JSON-LD 1.0 to access metadata, which did not support links from nested JSON objects. This approach was successful and effective in that there are several implementations in wide use across the scientific communities.

Now that JSON-LD 1.1 has been released, it is possible that a more strict multi-dimensional approach could be adopted, though the JSON nesing of objects that is required may introduce unacceptable processing overheads. The adavntage would be possible full alignment with OGC CIS JSON.

### Ideas from Met Ocean DWG session
Clarify interactions with rest of APIs
Best practices for metadata, and STAC intereacting with API - Records
Inspire tryng to figure out how to assess APIs. Currently looking at API - Features as only published standard
Use TestBed 16 DAPA Engineering Report for ideas and approaches

### Data/Metadata search and discovery and usage
A lot of work ha been done by the Research Data Alliance and its various Task Forces. The [Data Discovery Paradigms Interest Group](https://www.rd-alliance.org/groups/data-discovery-paradigms-ig) ranked issues at set up several Task Forces, most of which have reported into other groups.

* [Best Practice for Data Repository on Data Discovery ](https://docs.google.com/document/d/1qCI0ZPVknibPGJGP3Ol1xn_lvtqfwlM6tFFL1aw0DBA/edit)

* [Best Practice for Data Providers](https://docs.google.com/document/d/1V-1z8jFlEoaxeNgX6NsSslEYvkIqIzdYQyYqEGmSyms/edit)

* [Best Practices for Data Seekers/Users](https://docs.google.com/document/d/130e2k5RJDUOk14T8VwPD6qMLmRmdRoTzKbF_QW6-8Ks/edit#)

The Data/Metadata Granularity Task Force is still meeting.