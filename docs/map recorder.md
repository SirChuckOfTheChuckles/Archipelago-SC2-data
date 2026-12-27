# Map recorder
A developer tool for recording per-map data for mutators by clicking on the map in-game, without opening the editor.
It records three things:
* One patrol **route** per map, as an ordered loop of waypoints
* **Safe zones**, as circles
* **Fortification** spots, as circles with a direction the defenses face

## Recording
Start a mission, enter `-debug`, and then use these commands. `-showmap` and `-god` help to look around in peace.

| Command | What it does |
| --- | --- |
| `-rec` | Starts the recorder, loads what was saved for this map, and shows the status |
| `-rec route` | Left-click adds the next waypoint |
| `-rec safe` | Left-click the center of a zone, then its edge |
| `-rec fort` | Left-click the center, then the edge, then the direction the defenses face |
| `-rec undo` | Removes the last click or entry of the current mode |
| `-rec clear` | Removes everything of the current mode |
| `-rec preview` | Starts or removes a neutral test fleet that flies the route |
| `-rec save` | Saves this map to the bank file |
| `-rec load` | Goes back to the last save |
| `-rec off` | Stops the recorder and hides the markers |

Everything is saved to `Documents/StarCraft II/Banks/ArchipelagoMapRecorder.SC2Bank`, with one section per map file.

## Adding recordings to the mod
Run this from the repository to copy all recorded maps into `AP_Triggers_MapDataTable.galaxy`:
```sh
python scripts/import_map_recorder.py
```
A recorded map replaces the earlier data for that map. Saving a map with nothing on it removes its data.

## Using the data in a mutator
Call `AP_MapData_load(AP_Core_SaveLoad_GetCurrentMapFile())`, then read the `AP_MapData_*` variables
described in `AP_Triggers_MapData.galaxy`.
