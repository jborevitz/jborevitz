# 845 Avonside

**In one line:** a steep mountain property where the landscape tools are built and tested, chosen because it is the hard case.

**[Explore the property in 3D](https://jborevitz.github.io/pylidarterrain/avonside-3d/)**: an interactive view of the terrain, trees by forest type, creeks, trails and pond sites.

| | |
|---|---|
| Region | Snowy Monaro, NSW |
| Area and elevation | 46.3 ha, 888 to 1197 m |
| Rainfall | 537 mm a year (SILO). Another dataset, BARRA-C2, reads much wetter, so rainfall is an open question |
| Evaporative demand | 1043 mm a year, reference evapotranspiration |
| Main parts | Top farm, upper forest, northerly woodland, lower forest flats |
| Owner | Justin Borevitz |
| Traditional Owners | To be confirmed with the local community |

## What we are asking

- Where does water go in a storm, and would small earthworks hold more of it?
- What is behind the eucalypt dieback on the block?
- Where should the herd be, and when?

## What has been measured

| Data | Where it is |
|---|---|
| Terrain at 3 m from airborne LiDAR | [pylidarterrain](https://github.com/jborevitz/pylidarterrain) |
| Light and evaporative demand, cell by cell | [pyterrainsol](https://github.com/jborevitz/pyterrainsol) |
| Wind exposure | [pyterrainwind](https://github.com/jborevitz/pyterrainwind) |
| Catchments and channels | [pychannelform](https://github.com/jborevitz/pychannelform) |
| Twenty years of weather, radar rain, tree cover | [terrasim-avonside](https://github.com/jborevitz/terrasim-avonside) |
| Building design file (DWG) | [pylidarterrain, data/house_model](https://github.com/jborevitz/pylidarterrain/tree/main/data/house_model) |

Weather and soil data carry their providers' terms, not this repo's licence. Each data folder says which.

## What we have found

- Potential evapotranspiration runs from 318 to 1103 mm a year across this one property.
- On slopes over 20 degrees, north-facing ground demands 1071 mm a year and south-facing ground 599.
- These are modelled values, not field measurements.

## Projects working here

[Precision Landscape Regeneration](../README.md#precision-landscape-regeneration), the [earthworks design](https://github.com/jborevitz/pylandstore) and [grazing](https://github.com/jborevitz/pylandgraze) (concept stage).

## Visiting and safety

Private property. By invitation only.

## Next

See [NOTES.md](../NOTES.md) for the current to-do list.
