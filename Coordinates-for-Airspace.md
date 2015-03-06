# Usage #
`airspace_coordinates` produces a [GeoJSON](http://geojson.org/) file for the polygon (with holes?) defining an airspace.

Remember to set the following environment variables: `DBUSR`, `DBPWD` and `DBNAME`.

```bash
   $ npm install
   $ ./airspace_coordinates 396 EBBUFIR
```


# Internals #
`airspace_coordinates` calls
* `airblocks_for_airspace` to get the list of AirBlocks (AB) that compose the relevant Airspace (AS) in the specified [AIRAC](http://en.wikipedia.org/wiki/Aeronautical_Information_Publication)
* `airblock_coordinates` to collect an AB's coordinates.
* `toGeoJSONPolygon` to transform the list of coordinates into a polygon in GeoJSON format



## List of ABs for one AS ##
For `EBBUFIR` (the [Upper](http://en.wikipedia.org/wiki/Upper_Information_Region) [Flight Information Region](http://en.wikipedia.org/wiki/Flight_information_region) of Belgium) we have:


```bash
   $  /airblocks_for_airspace 396 EBBUFIR
```
which returns 44 ABs (some of them below):

   ```txt
   035EB
   039EB
   049EB
   ...
   812EB
   853EB
   949EB
   999EB
   ```


The underlying SQL query (from PRUTEST schema) is:

   ```sql
   SELECT TWO_D_AREA_ID
      FROM ENV4.AV_BLOCK
      WHERE AC_ID = 396 AND AV_AIRSPACE_ID = 'EBBUFIR'; -- AC= AIRAC CYCLE
   ```


## Coordinates an AB polygon (clockwise) ##
For example `999EB` for (CFMU) AIRAC 396 has 16 point (lot/lan).
Executing 

```bash
   $  /airblock_coordinates 396 999EB
```

we get 16 point (Note that the polygon is not _closed_, i.e. the first and last coordinates do not coincide):

```
lon,lat
0054716E,494733N
0055000E,494330N
0055000E,494035N
0054400E,493540N
0054500E,493230N
0053431E,493139N
0052615E,493108N
0052710E,493249N
0052632E,493404N
0052514E,493604N
0052300E,493700N
0052218E,493731N
0051857E,493854N
0051728E,494038N
0053116E,494105N
```

The underlying query is:

   ```sql
   SELECT  VTX_LON_FROM, VTX_LAT_FROM
      FROM ENV4.BOUNDARY_SEGMENT
      WHERE  TWO_D_AREA_ID = '999EB'  AND AC_ID=396
      ORDER BY SEQUENCE_NUMBER; -- AC= AIRAC CYCLE
   ```


## Transform AB coordinate to a GeoJSON Polygon ##

   ```bash
   $ /toGeoJSONPolygon 999EB
   {
       "type": "FeatureCollection",
       "features": [
           {
               "type": "Feature",
               "geometry": {
                   "type": "Polygon",
                   "coordinates": [
                       [
                           [
                               [
                                   5.7877777777777775,
                                   49.7925
                               ],
                               [
                                   5.833333333333333,
                                   49.725
                               ],
                               [
                                   5.833333333333333,
                                   49.67638888888889
                               ],
                               [
                                   5.733333333333333,
                                   49.59444444444445
                               ],
                               [
                                   5.75,
                                   49.541666666666664
                               ],
                               [
                                   5.575277777777777,
                                   49.527499999999996
                               ],
                               [
                                   5.4375,
                                   49.51888888888889
                               ],
                               [
                                   5.452777777777778,
                                   49.54694444444444
                               ],
                               [
                                   5.442222222222222,
                                   49.56777777777778
                               ],
                               [
                                   5.420555555555556,
                                   49.60111111111111
                               ],
                               [
                                   5.383333333333334,
                                   49.61666666666667
                               ],
                               [
                                   5.371666666666666,
                                   49.625277777777775
                               ],
                               [
                                   5.315833333333333,
                                   49.64833333333333
                               ],
                               [
                                   5.291111111111111,
                                   49.67722222222222
                               ],
                               [
                                   5.521111111111111,
                                   49.68472222222222
                               ],
                               [
                                   5.7877777777777775,
                                   49.7925
                               ]
                           ]
                       ]
                   ]
               },
               "properties": { "id": "999EB" }
           }
       ]
   ```

## TODO: Merge all AB GeoJSON (in a topojson format?) ##

# Reference #
Initially inspired by [Mike's gist about topojson merge](http://bl.ocks.org/mbostock/5416405).