# OpenAlbedo map builder

Builds the map files behind OpenAlbedo Maps from open data, and publishes them to the Hugging Face dataset
[openalbedo/openalbedo-world-map](https://huggingface.co/datasets/openalbedo/openalbedo-world-map).
It is a public repository of its own so that the builds run free on GitHub Actions.

    OpenStreetMap, Overture Maps, GeoNames, ESA WorldCover
        -> this repository (GitHub Actions, twice a day)
        -> openalbedo/openalbedo-world-map (Hugging Face)
        -> OpenAlbedo Maps (the browser reads only the pieces it shows)

## Builds

| Workflow | What it makes | When |
|---|---|---|
| `expand_world_map.yml` | runs the region, buildings and roads builds, then writes the index | 04:23 and 16:23 UTC; search data on the 1st of the month |
| `build_map_regions.yml` | the base map of each region | called by the one above |
| `build_buildings_regions.yml` | building outlines of each region | called by the one above |
| `build_roads_regions.yml` | the road network and place names of each region | called by the one above |
| `build_world_overview.yml` | the whole world at low zoom | by hand |
| `build_landcover.yml` | land cover, for places OpenStreetMap has not mapped | by hand |
| `build_voices.yml` | spoken Ask-a-local lines, for `openalbedo/openalbedo-voices` | by hand |

## Folders

| Folder | What is in it |
|---|---|
| `scripts/` | one script per kind of file, plus publishing and checks |
| `openalbedo/` | the few modules of OpenAlbedo the scripts need |
| `data/` | the list of regions |

## Making a change

Run the changed script with `--help`, push, then run **Build OpenAlbedo Maps** by hand with `single-region` on a small
region such as `europe/monaco` before the next daily run.

The builds need three repository secrets: `HF_TOKEN_ANKITA`, `HF_TOKEN_JIBITESH` (Hugging Face write tokens, used in
turns) and `HF_DATASET_REPO`. Never print them, and never add a workflow that runs on pull requests from forks.

## Licence

The code may be viewed but not copied or used without written permission: see [LICENSE](LICENSE). The map data keeps
the licences of its sources: © OpenStreetMap contributors (ODbL), Overture Maps Foundation, GeoNames (CC BY 4.0) and
ESA WorldCover (CC BY 4.0).
