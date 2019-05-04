## Parks & Gardens

Source: [https://overpass-turbo.eu](OSM Overpass)

```
/*
This query looks for nodes, ways and relations 
with the given key/value combination.
Choose your region and hit the Run button above!
*/
[out:json][timeout:25];
// gather results
(
  // query part for: “leisure=park”
  node["leisure"="park"]({{bbox}});
  node["leisure"="garden"]({{bbox}});
  way["leisure"="park"]({{bbox}});
  way["leisure"="garden"]({{bbox}});
  relation["leisure"="park"]({{bbox}});
);
// print results
out body;
>;
out skel qt;
```


