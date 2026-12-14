# Retrieve notes by bounding box

Returns the existing notes in the specified bounding box. The notes will
be ordered by the date of their last change, the most recent one will be
first.

## Usage

``` r
osm_read_bbox_notes(
  bbox,
  limit = 100,
  closed = 7,
  format = c("R", "sf", "xml", "rss", "json", "gpx")
)
```

## Arguments

- bbox:

  Coordinates for the area to retrieve the notes from
  (`left,bottom,right,top`). Floating point numbers in degrees,
  expressing a valid bounding box, not larger than the configured size
  limit, 25 square degrees, not overlapping the dateline. It can be
  specified by a character, matrix, vector, `bbox` object from sf, a
  `SpatExtent` from terra. Unnamed vectors and matrices will be sorted
  appropriately and must merely be in the order (`x`, `y`, `x`, `y`) or
  `x` in the first column and `y` in the second column.

- limit:

  Specifies the number of entries returned at max. A value between 1 and
  10000 is valid. Default to 100.

- closed:

  Specifies the number of days a note needs to be closed to no longer be
  returned. A value of 0 means only open notes are returned. A value of
  -1 means all notes are returned. Default to 7.

- format:

  Format of the output. Can be `"R"` (default), `"sf"` `"xml"`, `"rss"`,
  `"json"` or `"gpx"`.

## Value

If `format = "R"`, returns a data frame with one map note per row. If
`format = "sf"`, returns a `sf` object from sf.

### `format = "xml"`

Returns a
[xml2::xml_document](http://xml2.r-lib.org/reference/oldclass.md) with
the following format:

    <?xml version="1.0" encoding="UTF-8"?>
    <osm version="0.6" generator="OpenStreetMap server" copyright="OpenStreetMap and contributors" attribution="https://www.openstreetmap.org/copyright" license="https://opendatacommons.org/licenses/odbl/1-0/">
      <note lon="0.1000000" lat="51.0000000">
        <id>16659</id>
        <url>https://master.apis.dev.openstreetmap.org/api/0.6/notes/16659</url>
        <comment_url>https://master.apis.dev.openstreetmap.org/api/0.6/notes/16659/comment</comment_url>
        <close_url>https://master.apis.dev.openstreetmap.org/api/0.6/notes/16659/close</close_url>
        <date_created>2019-06-15 08:26:04 UTC</date_created>
        <status>open</status>
        <comments>
          <comment>
            <date>2019-06-15 08:26:04 UTC</date>
            <uid>1234</uid>
            <user>userName</user>
            <user_url>https://master.apis.dev.openstreetmap.org/user/userName</user_url>
            <action>opened</action>
            <text>ThisIsANote</text>
            <html>&lt;p&gt;ThisIsANote&lt;/p&gt;</html>
          </comment>
          ...
        </comments>
      </note>
      ...
    </osm>

### `format = "json"`

Returns a list with the following json structure:

    {
      "type": "FeatureCollection",
      "features": [
        {
          "type": "Feature",
          "geometry": {"type": "Point", "coordinates": [0.1000000, 51.0000000]},
          "properties": {
            "id": 16659,
            "url": "https://master.apis.dev.openstreetmap.org/api/0.6/notes/16659.json",
            "comment_url": "https://master.apis.dev.openstreetmap.org/api/0.6/notes/16659/comment.json",
            "close_url": "https://master.apis.dev.openstreetmap.org/api/0.6/notes/16659/close.json",
            "date_created": "2019-06-15 08:26:04 UTC",
            "status": "open",
            "comments": [
              {"date": "2019-06-15 08:26:04 UTC", "uid": 1234, "user": "userName", "user_url": "https://master.apis.dev.openstreetmap.org/user/userName", "action": "opened", "text": "ThisIsANote", "html": "<p>ThisIsANote</p>"},
              ...
            ]
          }
        }
      ]
    }

### `format = "rss"` & `format = "gpx"`

For `format` in `"rss"`, and `"gpx"`, a
[xml2::xml_document](http://xml2.r-lib.org/reference/oldclass.md) with
the corresponding format.

## Note

The comment properties (`uid`, `user`, `user_url`) will be omitted if
the comment was anonymous.

## See also

Other get notes' functions:
[`osm_feed_notes()`](https://docs.ropensci.org/osmapiR/reference/osm_feed_notes.md),
[`osm_get_notes()`](https://docs.ropensci.org/osmapiR/reference/osm_get_notes.md),
[`osm_search_notes()`](https://docs.ropensci.org/osmapiR/reference/osm_search_notes.md)

## Examples

``` r
notes <- osm_read_bbox_notes(bbox = c(3.7854767, 39.7837403, 4.3347931, 40.1011851), limit = 10)
## bbox as a character value also works (bbox = "3.7854767,39.7837403,4.3347931,40.1011851").
notes
#>          lon        lat      id
#> 1  4.1791850 39.9159690 5593417
#> 2  4.1320825 39.9870695 4597556
#> 3  4.1320450 39.9870800 4599282
#> 4  4.1423607 39.9470515 3091424
#> 5  4.1381778 39.9361454 4781254
#> 6  4.1157733 39.9203145 3878025
#> 7  4.0681390 39.9053450 5352866
#> 8  4.0534009 39.9196354 4938003
#> 9  4.0446157 39.9139244 4983885
#> 10 4.0306306 39.9304800 4550319
#>                                                        url comment_url
#> 1  https://api.openstreetmap.org/api/0.6/notes/5593417.xml        <NA>
#> 2  https://api.openstreetmap.org/api/0.6/notes/4597556.xml        <NA>
#> 3  https://api.openstreetmap.org/api/0.6/notes/4599282.xml        <NA>
#> 4  https://api.openstreetmap.org/api/0.6/notes/3091424.xml        <NA>
#> 5  https://api.openstreetmap.org/api/0.6/notes/4781254.xml        <NA>
#> 6  https://api.openstreetmap.org/api/0.6/notes/3878025.xml        <NA>
#> 7  https://api.openstreetmap.org/api/0.6/notes/5352866.xml        <NA>
#> 8  https://api.openstreetmap.org/api/0.6/notes/4938003.xml        <NA>
#> 9  https://api.openstreetmap.org/api/0.6/notes/4983885.xml        <NA>
#> 10 https://api.openstreetmap.org/api/0.6/notes/4550319.xml        <NA>
#>    close_url        date_created status
#> 1       <NA> 2026-10-21 16:47:07 closed
#> 2       <NA> 2025-01-22 10:49:05 closed
#> 3       <NA> 2025-01-23 18:15:55 closed
#> 4       <NA> 2022-03-17 08:11:48 closed
#> 5       <NA> 2025-05-29 22:33:23 closed
#> 6       <NA> 2023-09-08 18:22:38 closed
#> 7       <NA> 2026-06-20 11:13:17 closed
#> 8       <NA> 2025-08-30 17:39:23 closed
#> 9       <NA> 2025-09-29 08:20:59 closed
#> 10      <NA> 2024-12-11 13:31:22 closed
#>                                                           comments
#> 1  2 comments from 2026-10-21 to 2026-12-13 by NA, Hugoren Mart...
#> 2  2 comments from 2025-01-22 to 2026-12-13 by Pan Perníček, Hu...
#> 3  2 comments from 2025-01-23 to 2026-12-13 by NA, Hugoren Mart...
#> 4  2 comments from 2022-03-17 to 2026-12-13 by Matyjace, Hugore...
#> 5  2 comments from 2025-05-29 to 2026-12-13 by Accai, Hugoren M...
#> 6  2 comments from 2023-09-08 to 2026-12-13 by diibv, Hugoren M...
#> 7  2 comments from 2026-06-20 to 2026-12-13 by neich, Hugoren M...
#> 8  2 comments from 2025-08-30 to 2026-12-13 by diibv, Hugoren M...
#> 9  2 comments from 2025-09-29 to 2026-12-13 by PiaVespRoll, Hug...
#> 10 3 comments from 2024-12-11 to 2026-12-13 by Pan Perníček, ka...
```
