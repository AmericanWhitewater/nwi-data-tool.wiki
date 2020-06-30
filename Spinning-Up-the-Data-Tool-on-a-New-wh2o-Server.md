This page documents how to perform typical tasks using the `nwi-data-tool` on a newly built wh2o server.

## Setup

* Install the data tool: `git clone https://github.com/AmericanWhitewater/nwi-data-tool.git`
* Install data tool dependencies:
* * npm install
* * `sudo apt-get install gdal-bin p7zip-full pv`
* Install [tippecanoe](https://github.com/mapbox/tippecanoe) and dependencies
```
sudo apt-get install build-essential libsqlite3-dev zlib1g-dev
git clone https://github.com/mapbox/tippecanoe.git tippecanoe
cd tippecanoe
make -j
make install
```
* create the `reaches_class` data type in `nhd` database by doing either:
* * `pg_dump -U wh2o -h localhost --schema-only | psql -U wh2o -h localhost nhd` (untested, loads entire schema)
* * extract the `reaches_class` creation SQL from the output of `pg_dump -U wh2o -h localhost --schema-only -f wh2o_schema.sql` manually in a text editor, then load it with `psql -U wh2o -h localhost -d nhd reaches_class.sql`
* load the `reaches` table into the `nhd` database
* * `pg_dump -U wh2o -h localhost -t reaches wh2o | psql -U wh2o -h localhost nhd`
* set DATABASE_URL env var: `export DATABASE_URL=postgres://wh2o:wh2o@localhost/nhd`

## Executing Commands

* `make all` processes the entire dataset (which will likely take a long time, especially the first time it runs when it has to download multiple GB of NHD)
* Look at the `exports` section of the `Makefile` to see what output products are available

## Common Tasks

* Generating geoms for existing `wh2o` database and updating said database
```
make exports/updated_reaches.sql.gz
gzip -dc updated_reaches.sql.gz | psql -U wh2o -d wh2o -h localhost
psql -d wh2o -U wh2o -h localhost -c "update reaches set geom=updated_reaches.geom from updated_reaches where updated_reaches.reach_id = reaches.id and updated_reaches.revision = reaches.revision"
psql -d wh2o -U wh2o -h localhost -c "drop table updated_reaches"
```
* Exporting reach_segments shapefile: `make exports/reach_segments/reach_segments.shp`

## Troubleshooting

This has failed in a lot of different ways on different environments. This section just holds helpful tidbits that are not obvious.

* If you've already run it and it's created the tables it needs...it won't process them again. So for example, it splits `reaches` into a variety of `reaches_#{hu4}` tables in the `tmp` schema. Once those tables exist, it won't attempt to re-process `reaches` into the sub-tables. So if something went wrong (in my case, I didn't have the full WBDHU4 dataset loaded), re-running it won't work even once you've solved the underlying problem unless you drop the tables first.
