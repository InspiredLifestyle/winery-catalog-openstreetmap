OpenStreetMap layer of the Racked winery catalog, version 0.15.2

(c) OpenStreetMap contributors. This database is made available under the Open Database License (LICENSE.txt).

What it is
  The wineries, breweries and distilleries of the catalog that come from OpenStreetMap, with every change made to them.

Files (CSV, UTF-8, comma, every cell in quotes, an empty field means no value)
  producers.csv      businesses with an OpenStreetMap object among their records; osm_member_ids names those objects
  facilities.csv     production places from OpenStreetMap
  tasting_rooms.csv  places to visit from OpenStreetMap
  links.csv          which business belongs to which of these places; it may name a business that is not in producers.csv
  room_facts.csv     facts read from OpenStreetMap tags
  points.csv         positions from OpenStreetMap used on places that come from another source
  aliases.csv        ids that were merged into an id of the first three files
  manifest.json      rows and SHA-256 of each file, and the catalog they were made from

How it was changed
  Objects for the same business were merged, names and websites were chosen among the merged records, phone numbers and
  opening hours were completed from the businesses' own websites, and some places were corrected by hand. Opening hours
  that are only days and times are written in one plain weekly form, with the same meaning. A place whose
  coords_source is "curated" has a position set by hand. Where coords_source names a source that is neither OpenStreetMap
  nor "curated", lat and lon are empty: that position is not ours to give. removed_at marks a row no longer in use.
