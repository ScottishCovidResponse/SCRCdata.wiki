The download_from_url() function is contained within the SCRCdataAPI package

```
download_from_url(
      url = "http://sedsh127.sedsh.gov.uk",
      path = file.path("Atom_data", "ScotGov", "ZippedShapefiles",
                       "SG_DataZoneBdry_2011.zip"),
      local = file.path("data-raw", "datazone_shapefile"))
```