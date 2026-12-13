# Green Tokyo Map

A live vector map for M, showing all of the gardens, parks, and major greenery in the Tokyo metro greater area.

- `index.html`: the page
- `tokyo.pmtiles`: all the map data as vector tiles, in one file (zoom levels 9 to 14; the browser keeps it sharp when you zoom in further)
- `fonts/`: subsets of Maru Sans JP and Inter Bold, holding only the characters the page uses
- `vendor/`: MapLibre GL JS 4.7.1 and PMTiles 3.2.1
"A single point in space and time, how lovely"

## Preview locally
Run `python3 -m http.server` in this folder, then open http://localhost:8000. 