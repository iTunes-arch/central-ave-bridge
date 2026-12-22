# Central Ave viaduct, Hanson Park, Chicago: browser simulation

Live at the GitHub Pages site for this repository. `index.html` is one self-contained file and also works offline.
URL options: `?q=ultra|high|balanced|battery` sets quality (phones default to balanced), `?t=19.9` sets the hour (local time, June 21), `?v=0..12` opens a camera view.

## Built from real data
- Building footprints, stories, year built, addresses and names: City of Chicago building footprints (2015 release, MIT).
- Streets, widths, classes and elevation levels: City of Chicago street centerlines (2015 release, MIT).
- Metra MD-W track alignment and the Hanson Park stop: Metra GTFS.
- Main bridge: FHWA National Bridge Inventory 016654700000000 (2004, steel continuous multi-beam, 3 spans, 46.6 m main span, 80.1 m long, 21.3 m deck, 4 lanes).
- Homer St underpass: NBI 016654900000000 (2004, prestressed concrete, 21.3 m span, 23.7 m deck). The inventory calls the road under it "Access Dr".
- Sun position for Chicago on June 21, including real sunrise and sunset times.

## Estimated
- The ramp height profile, girder spacing, pier and stair layout, railings, fence, lights and power poles are estimated from the inventory figures and station descriptions.
- Central meets Grand Ave at a signalized street-level intersection. A 2023 city traffic study for 5501 W Grand describes it that way, but the 2015 street file marks Central as elevated there.
- Facade materials, window layouts and roof types are picked from building type, size, age and street, not surveyed building by building.
- Trees, parked cars and traffic are placed by rule. The wider city past about 900 m is generic.
- The open land southwest of the bridge has no buildings in the 2015 footprint data. Anything built there since isn't shown.

## No AI imagery
All textures are drawn in code (canvas). No AI image or video generation was used anywhere in this build.

## Credits
- City of Chicago data portal: building footprints and street centerlines (MIT).
- Metra GTFS.
- Map data © OpenStreetMap contributors, ODbL.
- FHWA National Bridge Inventory.
- three.js (MIT), see THIRD-PARTY-LICENSES.txt.
