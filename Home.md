h1. ICOS Access to data and metadata from the european Integrated Carbon Observation System, ICOS. The Carbon Poral is a one stop shop for european high quality greenhouse gas measurements.  This API is for users who like to have an easy access to the most common data objects and information about the research stations.

*Version:* 0.1.0

----

{toc:printable=true|style=square|minLevel=2|maxLevel=3|type=list|outline=false|include=.*}

h2. Endpoints

    h3. icoscp.getCollections
    {status:colour=Yellow|title=get|subtle=false}
    {code}
    get /collections/
    {code}
    *Summary:* collections
    *Description:* No parameters returns a list of collection id&#39;s with a short description for each collection (what kind of data is included, size, data object id&#39;s.)


    h4. Parameters



        h5. Query Parameters
        ||Name||Description||Required||Default||Pattern||
        |id |Collection id returns a list of data object descriptors, included in a specific collection.  |(x) |null |  |

|limit |limit the amount of entries returned. Very useful to test your query before you possibly get a list of thousands fo entries. |(x) |null |  |





    h4. Responses
        *Status Code:* 200
        *Message:*     data collection
        {code:title=Response Type}

        {code}
        See [#models]



        {code:title=Response Schema |collapse=true}
{
  "description" : "data collection"
}
        {code}
    ----

    h3. icoscp.getData
    {status:colour=Yellow|title=get|subtle=false}
    {code}
    get /data/
    {code}
    *Summary:* data
    *Description:* Download a list of data objects or if you provide a valid data object ID, you get the information about that specific digital object. If you don&#39;t set the paramater \&quot;limit\&quot;, by default we set a limit of 25.  If you want \&quot;all\&quot; you need to set limit to -1. But be very careful, we have thousands of data objects.


    h4. Parameters



        h5. Query Parameters
        ||Name||Description||Required||Default||Pattern||
        |id |please provide a vlid digital object id to download data |(x) |null |  |

|theme |This is a filter for data belonging to: - ATC (atmosphere) - ETC (ecosystem) - OTC (ocean) |(x) |null |  |

|startDate |The measurement/observation data first time stamp is...yyyymmdd  |(x) |null |  |

|endDate |The measurement/observation data last time stamp is...yyyymmdd |(x) |null |  |

|variable |This is a full list of variables collected from the ICOS stations. Depending on the THEME and CLASS of the station, not all the variables are available. |(x) |null |  |

|limit |You can limit the returned list to N entries.  |(x) |null |  |





    h4. Responses
        *Status Code:* 200
        *Message:*     OK
        {code:title=Response Type}

        {code}
        See [#models]



        {code:title=Response Schema |collapse=true}
{
  "description" : "OK"
}
        {code}
    ----

    h3. icoscp.getDownload
    {status:colour=Yellow|title=get|subtle=false}
    {code}
    get /download/
    {code}
    *Summary:* 
    *Description:* Download specific data objects.


    h4. Parameters



        h5. Query Parameters
        ||Name||Description||Required||Default||Pattern||
        |id |Digital object identifier.Provide an array of id&#39;s in the form [id1, id2, id3]. For a single file you still need to provide an array, with only one entry [id1]. |(/) |null |  |

|format |The files you download are normally combined with meta data, licence information citation strings, etc. Hence we will pack these files together. By default you get a zip file. |(x) |null |  |





    h4. Responses
        *Status Code:* 200
        *Message:*     download completed
        {code:title=Response Type}

        {code}
        See [#models]



        {code:title=Response Schema |collapse=true}
{
  "description" : "download completed"
}
        {code}
    ----

    h3. icoscp.getProvisionalStations
    {status:colour=Yellow|title=get|subtle=false}
    {code}
    get /stations/provisional/
    {code}
    *Summary:* provisional
    *Description:* get a list of icos stations in the labeling process


    h4. Parameters



        h5. Query Parameters
        ||Name||Description||Required||Default||Pattern||
        |country |Returns a list of stations for a specific country. https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2#WO |(x) |null |  |

|theme |ICOS has three main distinction of themes, where green hous gas measurments are collected: OTC (Ocean), ETC (Ecosystem), ATC (Atmosphere).  |(x) |null |  |





    h4. Responses
        *Status Code:* 200
        *Message:*     provisional icos stations
        {code:title=Response Type}

        {code}
        See [#models]



        {code:title=Response Schema |collapse=true}
{
  "description" : "provisional icos stations"
}
        {code}
    ----

    h3. icoscp.getStations
    {status:colour=Yellow|title=get|subtle=false}
    {code}
    get /stations/
    {code}
    *Summary:* stations
    *Description:* without any parameters returns a list of all labeled and certified ICOS stations.


    h4. Parameters



        h5. Query Parameters
        ||Name||Description||Required||Default||Pattern||
        |country |Returns a list of stations for a specific country. https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2#WO |(x) |null |  |

|id |Return the metadata about an ICOS station. The same information as seen online at the \&quot;landing page\&quot;. The landing page URL is returned with the parameter \&quot;url\&quot; |(x) |null |  |

|theme |ICOS has three main distinction of themes, where green hous gas measurments are collected: OTC (Ocean), ETC (Ecosystem), ATC (Atmosphere).  |(x) |null |  |

|class |ICOS has two levels of station classifiction. Class 2: a minimum common set of variables for each theme are collected. Class 1: on top of Class 2, a defined extended set of variables is measured.  |(x) |null |  |

|bb |bounding box. If you provide latitude and longitude of the top left corner and bottom right corner of a box, you will get a list of icos stations within that box. Example: api/stations?bb&#x3D;[50,-10, 30, 15] |(x) |null |  |





    h4. Responses
        *Status Code:* 200
        *Message:*     ICOS certified stations
        {code:title=Response Type}

        {code}
        See [#models]



        {code:title=Response Schema |collapse=true}
{
  "description" : "ICOS certified stations"
}
        {code}
    ----

h2. Models

