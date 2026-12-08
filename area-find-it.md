---
layout: default
title: "Finding what is near you"
permalink: /know-your-area/find-it/
---

# Finding what is near you

[OpenStreetMap](https://www.openstreetmap.org/) is a free map of the world built by volunteers, and it records far more than roads: pharmacies, springs, allotments, hire depots and much else. With a free website called Overpass Turbo you can search it for everything within walking distance of a point and download the results. It takes about ten minutes the first time.

<figure class="illustration"><img src="/assets/images/illustrations/find-it-on-the-map.svg" alt="Cartoon of two neighbours at a table, one pointing at a laptop showing a map with pins and the other holding a printed list, under a banner reading Find it on the map." width="960" height="420"></figure>

## Choose a centre point

The search below finds everything within a set distance of one point. Our example is centred on the Council House in Nottingham's Old Market Square, at latitude 52.9533 and longitude -1.1486.

To use your own area, find the latitude and longitude of a point near you. On [OpenStreetMap](https://www.openstreetmap.org/), right-click the map and choose "Show address": the two numbers at the top of the panel on the left are the latitude and longitude. If you plan to share your map or your list, centre it on a public landmark such as a church, library or market square rather than your own front door.

## Run the search in Overpass Turbo

1. Open [overpass-turbo.eu](https://overpass-turbo.eu/), ideally on a laptop or desktop.
2. Delete the sample text in the left-hand panel and paste in the search below.
3. If you are not using the Nottingham example, replace every `52.9533,-1.1486` with your own latitude and longitude.
4. Press **Run**. If a warning says the result is large, choose to continue.
5. The map opens on Rome by default. Click the magnifying glass button on the left of the map ("zoom to data") to jump to your results.
6. Click **Export**, then download the results as **GeoJSON**. This is the file you will use for your list and map.

```
[out:json][timeout:180];
(
  // Water
  nwr[natural=spring](around:5000,52.9533,-1.1486);
  nwr[man_made~"water_well|water_tower|water_tap"](around:5000,52.9533,-1.1486);
  nwr[amenity~"drinking_water|water_point"](around:5000,52.9533,-1.1486);
  way[waterway~"river|canal|stream"](around:5000,52.9533,-1.1486);
  nwr[natural=water](around:5000,52.9533,-1.1486);
  nwr[landuse=reservoir](around:5000,52.9533,-1.1486);

  // Health
  nwr[amenity~"pharmacy|hospital|clinic|doctors|dentist|veterinary"](around:5000,52.9533,-1.1486);
  nwr[social_facility=nursing_home](around:5000,52.9533,-1.1486);

  // Food
  nwr[shop~"supermarket|convenience|wholesale|butcher|farm"](around:5000,52.9533,-1.1486);
  nwr[landuse~"allotments|farmland|orchard"](around:5000,52.9533,-1.1486);
  nwr[leisure=garden]["garden:type"~"community|allotment"](around:5000,52.9533,-1.1486);

  // Tools, fuel and supplies
  nwr[shop~"garden_centre|hardware|doityourself|trade|agrarian|swimming_pool"](around:5000,52.9533,-1.1486);
  nwr[amenity=fuel](around:5000,52.9533,-1.1486);

  // Power, pumps and repairs
  nwr[shop~"tool_hire|rental|garden_machinery|car_parts|car_repair|motorcycle|boat|caravan|electrical|plumbing"](around:5000,52.9533,-1.1486);
  nwr[craft~"electrician|plumber|hvac|agricultural_engines"](around:5000,52.9533,-1.1486);
  nwr[amenity=fire_station](around:5000,52.9533,-1.1486);
  nwr[landuse=industrial](around:5000,52.9533,-1.1486);
);
out center;
```

### Choosing how far to search

The `5000` in each line is the distance in metres. 5 km is about an hour's walk. If you would need to walk there and back in a day, carrying water or supplies, 12 km (`12000`) is a sensible limit: about three hours each way at 4 km an hour. A bigger area returns far more results and can time out. If that happens, delete some sections, run the search a few times with one or two sections each, and export each run as its own file.

### What the search will miss

OpenStreetMap is only as complete as the volunteers have made it. In towns and cities it is usually good for shops, pharmacies and surgeries, but patchy for trade counters, hire depots, wells and springs. Walk your area, add what is missing to your list by hand, and if you can, add it to OpenStreetMap too so the next person benefits.

## Next steps

Once you have your file, turn it into a [printed list and a marked-up map](/know-your-area/paper-maps/).

{% include help-wanted.html %}
