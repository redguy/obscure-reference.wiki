## Parks & Gardens

* Source: [OSM Overpass](https://overpass-turbo.eu)
* Format: `GeoJSON` and others
* Realtime: No
* Needs postprocessing to "expand" to include "areas near water"

```
[out:json][timeout:25];
(
  node["leisure"="park"](49.980000,14.250000,50.150000,14.600000);
  node["leisure"="garden"](49.980000,14.250000,50.150000,14.600000);
  way["leisure"="park"](49.980000,14.250000,50.150000,14.600000);
  way["leisure"="garden"](49.980000,14.250000,50.150000,14.600000);
  relation["leisure"="park"](49.980000,14.250000,50.150000,14.600000);
  relation["leisure"="garden"](49.980000,14.250000,50.150000,14.600000);
);
out body;
>;
out skel qt;
```

## Water
* Source: [OSM](https://overpass-turbo.eu/#)
* Format: GeoJSON
* Realtime: no

```
[out:json][timeout:25];
(
  node["natural"="water"](49.980000,14.250000,50.150000,14.600000);
  way["natural"="water"](49.980000,14.250000,50.150000,14.600000);
  relation["natural"="water"](49.980000,14.250000,50.150000,14.600000);

  node["waterway"="river"](49.980000,14.250000,50.150000,14.600000);
  way["waterway"="river"](49.980000,14.250000,50.150000,14.600000);
  relation["waterway"="river"](49.980000,14.250000,50.150000,14.600000);
  
  way["waterway"="riverbank"](49.980000,14.250000,50.150000,14.600000);
  relation["waterway"="riverbank"](49.980000,14.250000,50.150000,14.600000);
  
  node["landuse"="reservoir"](49.980000,14.250000,50.150000,14.600000);
  way["landuse"="reservoir"](49.980000,14.250000,50.150000,14.600000);
  relation["landuse"="reservoir"](49.980000,14.250000,50.150000,14.600000);

  node["amenity"="fountain"](49.980000,14.250000,50.150000,14.600000);
  way["amenity"="fountain"](49.980000,14.250000,50.150000,14.600000);
  relation["amenity"="fountain"](49.980000,14.250000,50.150000,14.600000);
);
out body;
>;
out skel qt;
```

## Noise map
* Source: http://opendata.praha.eu/dataset/ipr-hlukova_mapa_-_den
* Format: shapefile
* Realtime: no

