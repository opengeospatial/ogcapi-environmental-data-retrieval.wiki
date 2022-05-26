# *** Work in Progress ***

The following examples provide sample EDR paths, some context for what resource the URL path locates, and some idealized sample JSON. These are intended to give a developer or analyst specific details regarding how the EDR API works with various data types.

## Contents
- [All EDR APIs](#all-edr-apis)
- [Weather reanalysis](#weather-reanalysis)
- [Digital Elevation Model](#digital-elevation-model)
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

## `/collections/gridmet`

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

## `/collections/gridmet/position`

The position query provides access to the collection data at a given position for a defined set of parameters and time range. 

`/collections/gridmet/position?coords=POINT(-90 40)&datetime=2018-02-12T00:00:00Z/2018-02-15T00:00:00Z&parameter-name=precipitation,minimum_temperature,maximum_temperature&f=CoverageJSON`

<details><summary>Unroll for JSON Example</summary>
<p>

```json
{
  "type": "Coverage",
  "domain": {
    "type": "Domain",
    "domainType": "PointSeries",
    "axes": {
      "x": {
        "values": [-90]
      },
      "y": {
        "values": [40]
      },
      "t": {
        "values": ["2018-05-13", "2018-05-14", "2018-05-15", "2018-05-16", "2018-05-17", "2018-05-18", "2018-05-19", "2018-05-20", "2018-05-21", "2018-05-22", "2018-05-23", "2018-05-24", "2018-05-25", "2018-05-26", "2018-05-27", "2018-05-28", "2018-05-29", "2018-05-30", "2018-05-31", "2018-06-01", "2018-06-02", "2018-06-03", "2018-06-04", "2018-06-05", "2018-06-06", "2018-06-07", "2018-06-08", "2018-06-09", "2018-06-10", "2018-06-11", "2018-06-12", "2018-06-13", "2018-06-14", "2018-06-15", "2018-06-16", "2018-06-17", "2018-06-18", "2018-06-19", "2018-06-20", "2018-06-21", "2018-06-22", "2018-06-23", "2018-06-24", "2018-06-25", "2018-06-26", "2018-06-27", "2018-06-28", "2018-06-29", "2018-06-30", "2018-07-01", "2018-07-02", "2018-07-03", "2018-07-04", "2018-07-05", "2018-07-06", "2018-07-07", "2018-07-08", "2018-07-09", "2018-07-10", "2018-07-11", "2018-07-12", "2018-07-13", "2018-07-14", "2018-07-15", "2018-07-16", "2018-07-17", "2018-07-18", "2018-07-19", "2018-07-20", "2018-07-21", "2018-07-22", "2018-07-23", "2018-07-24", "2018-07-25", "2018-07-26", "2018-07-27", "2018-07-28", "2018-07-29", "2018-07-30", "2018-07-31", "2018-08-01", "2018-08-02", "2018-08-03", "2018-08-04", "2018-08-05", "2018-08-06", "2018-08-07", "2018-08-08", "2018-08-09", "2018-08-10", "2018-08-11", "2018-08-12", "2018-08-13"]
      }
    },
    "referencing": [
      {
        "coordinates": [
          "x",
          "y"
        ],
        "system": {
          "type": "GeographicCRS",
          "id": "http://www.opengis.net/def/crs/OGC/1.3/CRS84"
        }
      },
      {
        "coordinates": [
          "t"
        ],
        "system": {
          "type": "TemporalRS",
          "calendar": "Gregorian"
        }
      }
    ]
  },
  "parameters": {
    "precipitation_amount": {
      "type": "Parameter",
      "description": {
        "en": "long name for var"
      },
      "unit": {
        "label": {
          "en": "units for var"
        },
        "symbol": {
          "value": "symbol",
          "type": "uri for symbol"
        }
      },
      "observedProperty": {
        "id": "uri for observed property",
        "label": {
          "en": "label for obs prop"
        }
      }
    }
  },
  "ranges": {
    "precipitation_amount": {
      "type": "NdArray",
      "dataType": "float",
      "shape": [93],
      "axisNames": ["t"],
      "values": [0, 2.7, 1, 0, 0, 0.9, 0, 23.3, 1.4, 0, 0, 0, 15.7, 0, 0, 11.8, 20.6, 6.6, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0.6, 40.3, 1.1, 0, 0, 0.7, 0, 0, 0, 0, 21.7, 18.8, 6.2, 1.2, 0, 0, 0.6, 0.4, 0, 9.8, 0, 0, 2, 0, 5.7, 0, 9.3, 0, 0, 0, 0, 0, 0, 0, 0.7, 36.6, 0, 0.9, 0, 0, 6.9, 0, 0, 0, 0, 0, 0, 0, 0, 6.8, 37.7, 2.9, 13.1, 0, 1.2, 0, 0, 0, 1, 1.6, 0, 0, 0, 0, 0, 0]
    }
  }
}

```

</p>
</details>

## `/collections/gridmet/area`

The area query provides access to the collection data in a given polygonal area for a defined set of parameters and time range. 

`/collections/gridmet/area?coords=POLYGON((-90 40,-88 40,-88 38,-90 38,-90 40))&datetime=2018-02-12T00:00:00Z/2018-02-15T00:00:00Z&parameter-name=precipitation,minimum_temperature,maximum_temperature&f=CoverageJSON`

<details><summary>Unroll for JSON Example</summary>
<p>

```json
{
  {
   "type": "Coverage",
   "domain": {
     "type": "Domain",
     "domainType": "Grid",
     "axes": {
       "x": {
         "values": [-89.975, -89.9333, -89.8917, -89.85, -89.8083, -89.7667, -89.725, -89.6833, -89.6417, -89.6, -89.5583, -89.5167]
       },
       "y": {
         "values": [38.9833, 38.9417, 38.9, 38.8583, 38.8167, 38.775, 38.7333, 38.6917, 38.65, 38.6083, 38.5667, 38.525]
       },
       "t": {
         "values": ["2018-02-13T00:00:00Z", "2018-02-14T00:00:00Z"]
       }
     },
     "referencing": [
       {
         "coordinates": [
           "x",
           "y"
         ],
         "system": {
           "type": "GeographicCRS",
           "id": "http://www.opengis.net/def/crs/OGC/1.3/CRS84"
         }
       },
       {
         "coordinates": [
           "t"
         ],
         "system": {
           "type": "TemporalRS",
           "calendar": "Gregorian"
         }
       }
     ]
   },
   "parameters": {
     "precipitation_amount": {
       "type": "Parameter",
       "description": {
         "en": "long name for var"
       },
       "unit": {
         "label": {
           "en": "units for var"
         },
         "symbol": {
           "value": "symbol",
           "type": "uri for symbol"
         }
       },
       "observedProperty": {
         "id": "uri for observed property",
         "label": {
           "en": "label for obs prop"
         }
       }
     }
   },
   "ranges": {
     "precipitation_amount": {
       "type": "NdArray",
       "dataType": "float",
       "shape": [2, 12, 12],
       "axisNames": [
         "t",
         "y",
         "x"
       ],
       "values": [1, 0.8, 0.4, 0, 0, 0.4, 0.6, 0.7, 0.9, 1.1, 1.4, 1.5, 1.2, 0.9, 0.4, 0, 0, 0.4, 0.8, 1.1, 1.3, 1.6, 1.8, 1.9, 1.6, 1.4, 1, 0.8, 0.8, 1, 1.3, 1.5, 1.6, 2.1, 2.3, 2.2, 2.3, 2.2, 1.9, 1.7, 1.6, 1.7, 1.8, 2, 2.2, 2.8, 2.8, 2.7, 2.9, 2.8, 2.5, 2.3, 2.3, 2.5, 2.8, 3.2, 3.3, 3.5, 3.4, 3.3, 2.9, 2.8, 2.5, 2.5, 2.6, 3.2, 4.1, 4.8, 4.8, 4.3, 4, 3.8, 2.6, 2.5, 2.5, 2.8, 3.1, 3.8, 4.8, 5.4, 5.3, 4.8, 4.4, 4.2, 2.6, 3.1, 3.6, 3.7, 3.6, 4, 4.6, 5, 4.9, 4.6, 4.3, 4.2, 2.6, 3.2, 3.5, 3.7, 3.8, 4, 4.4, 4.5, 4.4, 4.2, 4, 4.3, 2.7, 3, 3.2, 3.4, 3.7, 3.9, 4.2, 4.2, 4.1, 3.9, 3.9, 4.2, 2.5, 2.6, 3, 3.2, 3.4, 3.5, 3.6, 3.5, 3.5, 3.6, 3.8, 4, 2.7, 2.8, 2.8, 2.9, 2.9, 2.9, 3, 3.2, 3.3, 3.4, 3.6, 3.7, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0.3, 0.3, 0.3, 0.4, 0, 0, 0, 0, 0, 0, 0.3, 0.5, 0.6, 0.5, 0.4, 0.5, 0, 0, 0, 0, 0.4, 0.5, 0.7, 0.9, 1, 0.8, 0.7, 0.8, 0, 0.3, 0.5, 0.5, 0.8, 1, 1, 1.2, 1.4, 1.3, 1.2, 1.3, 0.3, 0.6, 0.9, 1.1, 1.2, 1.3, 1.2, 1.2, 1.4, 1.3, 1.2, 1.1, 0.4, 0.8, 1.2, 1.1, 1.1, 1, 1, 1.1, 1.1, 0.8, 0.6, 0.5, 0.7, 0.9, 1.1, 0.8, 0.7, 0.6, 0.5, 0.5, 0.7, 0.5, 0.6, 0.8, 0.7, 0.7, 0.6, 0.4, 0.4, 0.5, 0.5, 0.5, 0.6, 0.5, 0.7, 1.2, 0, 0.3, 0.3, 0.4, 0.5, 0.4, 0.5, 0.4, 0.5, 0.8, 1.4, 1.9, 0, 0.4, 0.3, 0.4, 0.5, 0.5, 0.5, 0.7, 1.1, 1.9, 2.3, 2.4, 0.5, 0.5, 0.5, 0.8, 1, 1.1, 1.1, 1.5, 1.9, 2.3, 2.2, 2.1]
     }
   }
 }
}
```

</p>
</details>

# Digital Elevation Model

Retrieval of values from a gridded data source at a point, along a transect, or within a polygonal area is common when working with either continuous or categorical data sources. In this example, the EDR `collection` is a digital elevation model which represents land elevation on a rectilinear "raster" grid. Retrieval of elevation from such a data set along a transect, such as a cross section through a river valley is very common.  

## `/collections/dem`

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
        "id": "dem",
        "title": "Digital Elevation Model Example",
        "description": "Example Gridded Digital Elevation Model Collection",
        "keywords": [
          "elevation"
        ],
        "extent": {
          "spatial": {
            "bbox": [
              -15.0,
              48.0,
              5.0,
              62.0
            ],
            "crs": "GEOGCS[\"NAD83\",DATUM[\"North_American_Datum_1983\",SPHEROID[\"GRS 1980\",6378137,298.257222101,AUTHORITY[\"EPSG\",\"7019\"]],TOWGS84[0,0,0,0,0,0,0],AUTHORITY[\"EPSG\",\"6269\"]],PRIMEM[\"Greenwich\",0,AUTHORITY[\"EPSG\",\"8901\"]],UNIT[\"degree\",0.0174532925199433,AUTHORITY[\"EPSG\",\"9122\"]],AUTHORITY[\"EPSG\",\"4269\"]]"
          }
        },
        "crs": [
          {
            "name": "NAD83 + NAVD88 height",
            "wkt": "COMPD_CS[\"NAD83 + NAVD88 height\",GEOGCS[\"NAD83\",DATUM[\"North_American_Datum_1983\",SPHEROID[\"GRS 1980\",6378137,298.257222101,AUTHORITY[\"EPSG\",\"7019\"]],TOWGS84[0,0,0,0,0,0,0],AUTHORITY[\"EPSG\",\"6269\"]],PRIMEM[\"Greenwich\",0,AUTHORITY[\"EPSG\",\"8901\"]],UNIT[\"degree\",0.0174532925199433,AUTHORITY[\"EPSG\",\"9122\"]],AUTHORITY[\"EPSG\",\"4269\"]],VERT_CS[\"NAVD88 height\",VERT_DATUM[\"North American Vertical Datum 1988\",2005,AUTHORITY[\"EPSG\",\"5103\"],EXTENSION[\"PROJ4_GRIDS\",\"g2012a_conus.gtx,g2012a_alaska.gtx,g2012a_guam.gtx,g2012a_hawaii.gtx,g2012a_puertorico.gtx,g2012a_samoa.gtx\"]],UNIT[\"metre\",1,AUTHORITY[\"EPSG\",\"9001\"]],AXIS[\"Up\",UP],AUTHORITY[\"EPSG\",\"5703\"]],AUTHORITY[\"EPSG\",\"5498\"]]"
          }
        ],
        "distanceunits": [
          "km",
          "miles"
        ],
        "outputformat": [
          {
            "name": "geotiff"
          },
          {
            "name": "CoverageJSON"
          }
        ],
        "parameters": {
          "elevation": {
            "type": "Parameter",
            "description": {
              "en": "NAVD88 Elevation"
            },
            "unit": {
              "label": {
                "en": "Meters"
              },
              "symbol": {
                "value": "m",
                "type": "http://www.example.org/edr/metadata/units/m"
              }
            },
            "observedProperty": {
              "id": "http://www.example.org/edr/metadata/obsprop/elevation",
              "label": {
                "en": "land surface elevation"
              }
            },
            "measurementType": {
              "method": "mean"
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
            "href": "http://www.example.org/edr/collections/dem/position",
            "hreflang": "en",
            "rel": "data",
            "type": "position",
            "title": "position"
          },
          {
            "href": "http://www.example.org/edr/collections/dem/radius",
            "hreflang": "en",
            "rel": "data",
            "type": "radius",
            "title": "radius"
          },
          {
            "href": "http://www.example.org/edr/collections/dem/area",
            "hreflang": "en",
            "rel": "data",
            "type": "area",
            "title": "area"
          },
          {
            "href": "http://www.example.org/edr/collections/dem/trajectory",
            "hreflang": "en",
            "rel": "data",
            "type": "trajectory",
            "title": "trajectory"
          }
        ]
      }
    ]
  }
}
```

</p>
</details>

## `/collections/dem/area`

In the area query, the server will return a geotiff or CoverageJSON response. 

<details><summary>Unroll for JSON Example</summary>
<p>

```json
{
 "paste your example response document here"
}
```

</p>
</details>

## `/collections/dem/trajectory`

<details><summary>Unroll for JSON Example</summary>
<p>

```json
{
 "paste your example response document here"
}
```

</p>
</details>


# Monitoring Station Data

This mockup is intended to provide a minimal example of the Environmental Data Retrieval API used with a network of monitoring station data that can provide data as timeseries. 

## `/collections/stream_gage`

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

## `/collections/stream_gage/items`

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

## `/collections/stream_gage/locations`

Provides access to timeseries data for monitoring locations. These can be discovered through the `.../items` endpoint.

## `/collections/stream_gage/locations/{featureID}`

Provides access to the timeseries data for a particular monitoring location with EDR query parameters to filter on parameter and time.


Mark Burgoyne  http://labs.metoffice.gov.uk/edr 

Shane Mill     https://data-api.mdl.nws.noaa.gov/EDR-API 

Igor Andruska  http://ogcie.iblsoft.com:8089/oab/ 

Pete Trevelyan ESRI Image Server facade?

Peng Yue http://geos.whu.edu.cn/whu-edr-demo/