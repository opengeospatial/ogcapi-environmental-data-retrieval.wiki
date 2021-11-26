# *** Work in Progress ***

The following examples provide sample EDR paths, some context for what resource the URL path locates, and some idealized sample JSON. These are intended to give a developer or analyst specific details regarding how the EDR API works with various data types.

## Contents
- [All EDR APIs](#all-edr-apis)
- [Hydrologic Monitoring Station Data](#monitoring-station-data)

***

## To Be Added
> - A climate model or weather reanalysis might be accessed at a point or within a bounding rectangle.
> - Geospatial gridded data such as a digital elevation model might be accessed along a transect.
> - Weather information from meteorological stations might be queried within a specified polygon.
> - An ensemble of forecast model data might be accessed for a specific location.

***


# Template `{the following section is for development of new ones}`

_High level summary of the technical use cases shown in the example._

## `/collections/{collectionID}`

<details><summary>Unroll for JSON Example</summary>
<p>

```json
{
  "paste your example here"
}
```

</p>
</details>

## `/collections/{collectionID}/...`

_Summarize the query pattern of the example in a few sentences_

<details><summary>Unroll for JSON Example</summary>
<p>

```json
{
 "paste your example response document here"
}
```

</p>
</details>

## `/collections/{collectionID}/...`

An additional query endpoint on the same collection 

## `/collections/{collectionID}/.../{...}`

maybe explain a little more here.

# All EDR APIs

All EDR APIs will have the following two end points.

## `/`

Provides basic information about the API

## `/collections`

Lists all collections including collection info.

# Weather reanalysis

In this example, a simple weather reanalysis dataset is made available via EDR. 
A person may want to access a daily timeseries of precipitation and min/max
temperature for some time period for a point or polygonal area. For this 
example, the University of Idaho GridMet dataset has been used for inspiration.

## `/collections/{collectionID}`

The collection document includes the following elements:

- links: links to other representations of this document.
- collections: information about the current collection.
  - id: the `id` in the `{collectionID}` parameter of the current resource path
  - title: a title for the collection
  - description: an extended description of the collection
  - keywords: useful keywords for cataloging
  - extent: a bounding extent
  - crs: the coordinate reference system(s) supported by the collection
  - distanceunits: the distance units used by the collection
  - outputformat: supported output formats of the collection
  - parameters: parameters available from the collection
  - links: paths available relative to the collection

<details><summary>Unroll for JSON Example</summary>
<p>

```json
{
  {
    "links": [
      {
        "href": "http://www.example.org/edr/collections/",
        "hreflang": "en",
        "rel": "self",
        "type": "application/json"
      },
      {
        "href": "http://www.example.org/edr/collections/",
        "hreflang": "en",
        "rel": "alternate",
        "type": "text/html"
      },
      {
        "href": "http://www.example.org/edr/collections/",
        "hreflang": "en",
        "rel": "alternate",
        "type": "application/xml"
      }
    ],
    "collections": [
      {
        "id": "gridmet",
        "title": "Gridded Meteorological Data",
        "description": "Gridded historical meteorological data from the University of Idaho GridMet dataset",
        "keywords": [
          "temperature",
          "precipitation",
          "daily",
          "weather"
        ],
        "extent": {
          "spatial": {
            "bbox": [
              -15.0,
              48.0,
              5.0,
              62.0
            ],
            "crs": "GEOGCS[\"WGS 84\",DATUM[\"WGS_1984\",SPHEROID[\"WGS 84\",6378137,298.257223563,AUTHORITY[\"EPSG\",\"7030\"]],AUTHORITY[\"EPSG\",\"6326\"]],PRIMEM[\"Greenwich\",0,AUTHORITY[\"EPSG\",\"8901\"]],UNIT[\"degree\",0.01745329251994328,AUTHORITY[\"EPSG\",\"9122\"]],AUTHORITY[\"EPSG\",\"4326\"]]"
          },
          "temporal": {
            "interval": [
              "1979-01-01T00:00:00Z/2021-11-26T00:00:00Z"
            ],
            "trs": "TIMECRS[\"DateTime\",TDATUM[\"Gregorian Calendar\"],CS[TemporalDateTime,1],AXIS[\"Time (T)\",future]"
          }
        },
        "crs": [
          {
            "name": "CRS84",
            "wkt": "GEOGCS[\"WGS 84\",DATUM[\"WGS_1984\",SPHEROID[\"WGS 84\",6378137,298.257223563,AUTHORITY[\"EPSG\",\"7030\"]],AUTHORITY[\"EPSG\",\"6326\"]],PRIMEM[\"Greenwich\",0,AUTHORITY[\"EPSG\",\"8901\"]],UNIT[\"degree\",0.01745329251994328,AUTHORITY[\"EPSG\",\"9122\"]],AUTHORITY[\"EPSG\",\"4326\"]]"
          }
        ],
        "distanceunits": [
          "km",
          "miles"
        ],
        "outputformat": [
          {
            "name": "NetCDF"
          },
          {
            "name": "CoverageJSON"
          }
        ],
        "parameters": {
          "minimum_temperature": {
            "type": "Parameter",
            "description": {
              "en": "Minimum Daily Temperature"
            },
            "unit": {
              "label": {
                "en": "Degrees C"
              },
              "symbol": {
                "value": "C",
                "type": "http://www.example.org/edr/metadata/units/c"
              }
            },
            "observedProperty": {
              "id": "http://www.example.org/edr/metadata/obsprop/min_temp",
              "label": {
                "en": "Minimum Daily Temperature"
              }
            },
            "measurementType": {
              "method": "minimum",
              "period": "P1D"
            }
          },
          "maximum_temperature": {
            "type": "Parameter",
            "description": {
              "en": "Maximum Daily Temperature"
            },
            "unit": {
              "label": {
                "en": "Degrees C"
              },
              "symbol": {
                "value": "C",
                "type": "http://www.example.org/edr/metadata/units/c"
              }
            },
            "observedProperty": {
              "id": "http://www.example.org/edr/metadata/obsprop/max_temp",
              "label": {
                "en": "Maximum Daily Temperature"
              }
            },
            "measurementType": {
              "method": "maximum",
              "period": "P1D"
            }
          },
          "precipitation": {
            "type": "Parameter",
            "description": {
              "en": "Total Daily Precipitation"
            },
            "unit": {
              "label": {
                "en": "mm"
              },
              "symbol": {
                "value": "mm",
                "type": "http://www.example.org/edr/metadata/units/mm"
              }
            },
            "observedProperty": {
              "id": "http://www.example.org/edr/metadata/obsprop/daily_precip",
              "label": {
                "en": "Total Daily Precipitation"
              }
            },
            "measurementType": {
              "method": "sum",
              "period": "P1D"
            }
          }
        },
        "links": [
          {
            "href": "http://www.example.org/service-doc",
            "hreflang": "en",
            "rel": "service-doc",
            "type": "text/html",
            "title": "Service Documentation"
          },
          {
            "href": "http://www.example.org/license",
            "hreflang": "en",
            "rel": "license",
            "type": "text/html",
            "title": "license"
          },
          {
            "href": "http://www.example.org/edr/collections/gridmet/position",
            "hreflang": "en",
            "rel": "data",
            "type": "position",
            "title": "position"
          },
          {
            "href": "http://www.example.org/edr/collections/gridmet/radius",
            "hreflang": "en",
            "rel": "data",
            "type": "radius",
            "title": "radius"
          },
          {
            "href": "http://www.example.org/edr/collections/gridmet/area",
            "hreflang": "en",
            "rel": "data",
            "type": "area",
            "title": "area"
          }
        ]
      }
    ]
  }
}
```

</p>
</details>

## `/collections/{collectionID}/position`

The position query provides access to the collection data at a given position for a defined set of parameters and time range. 

`/collections/gridmet/position?coords=POINT(-90,40)&datetime=2018-02-12T00:00:00Z/2018-02-15T00:00:00Z&parameter-name=precipitation,minimum_temperature,maximum_temperature&f=CoverageJSON`

<details><summary>Unroll for JSON Example</summary>
<p>

```json
{
 "paste your example response document here"
}
```

</p>
</details>

## `/collections/{collectionID}/area`

The area query provides access to the collection data in a given polygonal area for a defined set of parameters and time range. 

`/collections/gridmet/area?coords=POLYGON((-90 40,-88 40,-88 38,-90 38,-90 40))&datetime=2018-02-12T00:00:00Z/2018-02-15T00:00:00Z&parameter-name=precipitation,minimum_temperature,maximum_temperature&f=CoverageJSON`

<details><summary>Unroll for JSON Example</summary>
<p>

```json
{
 "paste your example response document here"
}
```

</p>
</details>

## `/collections/{collectionID}/.../{...}`

maybe explain a little more here.

# Monitoring Station Data

This mockup is intended to provide a minimal example of the Environmental Data Retrieval API used with a network of monitoring station data that can provide data as timeseries. 

## `/collections/{collectionID}`

<details><summary>Unroll for JSON Example</summary>
<p>

```json
{
  "links": [
    {
      "href": "http://www.example.org/edr/collections/",
      "hreflang": "en",
      "rel": "self",
      "type": "application/json"
    },
    {
      "href": "http://www.example.org/edr/collections/",
      "hreflang": "en",
      "rel": "alternate",
      "type": "text/html"
    },
    {
      "href": "http://www.example.org/edr/collections/",
      "hreflang": "en",
      "rel": "alternate",
      "type": "application/xml"
    }
  ],
  "collections": [
    {
      "id": "stream_gage",
      "title": "Stream Gage Observations",
      "description": "Observations from stream gages operated by the USGS.",
      "keywords": [
        "streamflow",
        "stage"
      ],
      "extent": {
        "spatial": {
          "bbox": [
            -15.0,
            48.0,
            5.0,
            62.0
          ],
          "crs": "GEOGCS[\"WGS 84\",DATUM[\"WGS_1984\",SPHEROID[\"WGS 84\",6378137,298.257223563,AUTHORITY[\"EPSG\",\"7030\"]],AUTHORITY[\"EPSG\",\"6326\"]],PRIMEM[\"Greenwich\",0,AUTHORITY[\"EPSG\",\"8901\"]],UNIT[\"degree\",0.01745329251994328,AUTHORITY[\"EPSG\",\"9122\"]],AUTHORITY[\"EPSG\",\"4326\"]]"
        },
        "temporal": {
          "interval": [
            "2020-04-19T11:00:00Z/2020-06-30T09:00:00Z"
          ],
          "trs": "TIMECRS[\"DateTime\",TDATUM[\"Gregorian Calendar\"],CS[TemporalDateTime,1],AXIS[\"Time (T)\",future]"
        }
      },
      "crs": [
        {
          "name": "CRS84",
          "wkt": "GEOGCS[\"WGS 84\",DATUM[\"WGS_1984\",SPHEROID[\"WGS 84\",6378137,298.257223563,AUTHORITY[\"EPSG\",\"7030\"]],AUTHORITY[\"EPSG\",\"6326\"]],PRIMEM[\"Greenwich\",0,AUTHORITY[\"EPSG\",\"8901\"]],UNIT[\"degree\",0.01745329251994328,AUTHORITY[\"EPSG\",\"9122\"]],AUTHORITY[\"EPSG\",\"4326\"]]"
        }
      ],
      "distanceunits": [
        "km",
        "miles"
      ],
      "outputformat": [
        {
          "name": "GeoJSON",
          "data_schema": "http://www.example.org/edr/static/json/dp_schema.json"
        },
        {
          "name": "CoverageJSON"
        }
      ],
      "parameters": {
        "daily_streamflow": {
          "type": "Parameter",
          "description": {
            "en": "Daily Streamflow"
          },
          "unit": {
            "label": {
              "en": "Cubic Feet per Second"
            },
            "symbol": {
              "value": "ft³/s",
              "type": "http://www.example.org/edr/metadata/units/cfs"
            }
          },
          "observedProperty": {
            "id": "https://waterdata.usgs.gov/nwisweb/rdf?parmCd=00060",
            "label": {
              "en": "Streamflow"
            }
          },
          "measurementType": {
            "method": "mean",
            "period": "P1D"
          }
        },
        "gage_height": {
          "type": "Parameter",
          "description": {
            "en": "Instantaneous River Stage"
          },
          "unit": {
            "label": {
              "en": "ft"
            },
            "symbol": {
              "value": "ft",
              "type": "http://www.example.org/edr/metadata/units/ft"
            }
          },
          "observedProperty": {
            "id": "https://waterdata.usgs.gov/nwisweb/rdf?parmCd=00065",
            "label": {
              "en": "Gage Height"
            }
          },
          "measurementType": {
            "method": "instantaneous"
          }
        }
      },
      "links": [
        {
          "href": "http://www.example.org/service-doc",
          "hreflang": "en",
          "rel": "service-doc",
          "type": "text/html",
          "title": "license"
        },
        {
          "href": "http://www.example.org/license",
          "hreflang": "en",
          "rel": "license",
          "type": "text/html",
          "title": "license"
        },
        {
          "href": "http://www.example.org/edr/collections/stream_gages/position",
          "hreflang": "en",
          "rel": "data",
          "type": "position",
          "title": "position"
        },
        {
          "href": "http://www.example.org/edr/collections/stream_gages/radius",
          "hreflang": "en",
          "rel": "data",
          "type": "radius",
          "title": "radius"
        },
        {
          "href": "http://www.example.org/edr/collections/stream_gages/area",
          "hreflang": "en",
          "rel": "data",
          "type": "area",
          "title": "area"
        },
        {
          "href": "http://www.example.org/edr/collections/stream_gages/locations",
          "hreflang": "en",
          "rel": "data",
          "type": "location",
          "title": "location"
        },
        {
          "href": "http://www.example.org/edr/collections/stream_gages/items",
          "hreflang": "en",
          "rel": "data",
          "type": "items",
          "title": ""
        }
      ]
    }
  ]
}
```

</p>
</details>

## `/collections/{collectionID}/items`

OGC API Features interface that provides geoJSON, temporal, and parameter metadata for each item. This is ostensibly the catalog of data available from this EDR API as sampling features that already exist / are discoverable. For EDR, this would adhere to the EDRFeatureCollectionGeoJSON JSON Schema ([properties declared here](https://github.com/opengeospatial/Environmental-Data-Retrieval-API/blob/master/candidate-standard/openapi/EDR_OpenAPI.yaml#L2441) include: datetime, parametername, label, and edrqueryendpoint.)

<details><summary>Unroll for JSON Example</summary>
<p>

```json
{
  "type": "Feature",
  "geometry": {
    "type": "Point",
    "coordinates": [
      -69.7155556,
      46.70055555999999
    ]
  },
  "properties": {
    "datetime": "2018-02-12T00:00:00Z/2018-03-18T12:31:12Z",
    "label": "Monitoring site name",
    "parametername": [
      "daily_streamflow",
      "gage_height"
    ],
    "edrqueryendpoint": "https://labs.waterservices.usgs.gov/collections/stream_gage/locations/0123456789"
  },
  "id": "0123456789",
  "links": [
    {
      "rel": "self",
      "type": "application/geo+json",
      "title": "This document as GeoJSON",
      "href": "https://labs.waterservices.usgs.gov/collections/stream_gage/items/0123456789?f=json"
    },
    {
      "rel": "alternate",
      "type": "text/html",
      "title": "This document as HTML",
      "href": "https://labs.waterservices.usgs.gov/collections/stream_gage/items/0123456789?f=html"
    },
    {
      "rel": "collection",
      "type": "application/json",
      "title": "Reference Gages",
      "href": "https://labs.waterservices.usgs.gov/collections/stream_gage/"
    }
  ]
}
```

</p>
</details>

## `/collections/{collectionID}/locations`

Provides access to timeseries data for monitoring locations. These can be discovered through the `.../items` endpoint.

## `/collections/{collectionID}/locations/{featureID}`

Provides access to the timeseries data for a particular monitoring location with EDR query parameters to filter on parameter and time.


Mark Burgoyne  http://labs.metoffice.gov.uk/edr 

Shane Mill     https://data-api.mdl.nws.noaa.gov/EDR-API 

Igor Andruska  http://ogcie.iblsoft.com:8089/oab/ 

Pete Trevelyan ESRI Image Server facade?

Peng Yue http://geos.whu.edu.cn/whu-edr-demo/