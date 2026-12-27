# Watershed-based MeshCore region names (Portland / Willamette / Lower Columbia)

This is a **proposal** for MeshCore region names in the Portland area, based on official watershed (drainage basin) units. Feedback is welcome: please open an Issue.

## Adding, not replacing

These watershed names don't compete with other naming styles. City names, airport codes, state codes and wide areas like PNW can all stay in use. The idea is simply to add more names to the region tree so it gets richer, not to ask anyone to stop using what they use now.

## Why watersheds?

- Watershed boundaries are official, public and stable (USGS Watershed Boundary Dataset).
- Each unit has a number (HUC code), so a region name can always be traced back to an exact area.
- Rivers and creeks are names people already know, so the regions are easy to match with the real world.
- Watersheds follow the shape of the land. Their edges run along ridges and high ground, the drainage divides between valleys. MeshCore runs on LoRa, where terrain and line of sight shape how far a signal goes. So a region that follows the terrain is likely to match how radio actually travels. This is a working idea, not something measured yet; reports from real repeaters are welcome.
- Region names in use today tend to be city names, airport codes, state names or two-letter state codes, or wide areas like Cascadia or PNW. Watersheds nest from large to small (HUC-4 down to HUC-12), so they may be a practical way to cover smaller areas than a city or a state, while still fitting under those wider names.

## The region tree

Names are 19 characters or fewer (tested on a repeater). The top three levels (salmon-nation, cascadia, columbia-basin) are informal and have no official boundary. Click a HUC code to see that watershed drawn on a map (Geoconnex Reference Service, a public service that serves USGS watershed boundaries); the three informal levels have no map link.

| Region name | Official name (USGS WBD) | HUC code | Level |
|---|---|---|---|
| salmon-nation | none (informal bioregion) | none | – |
| cascadia | none (informal bioregion) | none | – |
| columbia-basin | none (informal; not a single WBD unit) | none | – |
| lower-columbia | Lower Columbia | [1708](https://reference.geoconnex.us/collections/hu04/items/1708) | HUC-4 |
| columbia-sandy | Lower Columbia-Sandy | [17080001](https://reference.geoconnex.us/collections/hu08/items/17080001) | HUC-8 |
| columbia-clatskanie | Lower Columbia-Clatskanie | [17080003](https://reference.geoconnex.us/collections/hu08/items/17080003) | HUC-8 |
| salmon-columbia | Salmon Creek-Frontal Columbia River | [1708000301](https://reference.geoconnex.us/collections/hu10/items/1708000301) | HUC-10 |
| willamette-basin | Willamette | [1709](https://reference.geoconnex.us/collections/hu04/items/1709) | HUC-4 |
| upper-willamette | Upper Willamette | [17090003](https://reference.geoconnex.us/collections/hu08/items/17090003) | HUC-8 |
| middle-willamette | Middle Willamette | [17090007](https://reference.geoconnex.us/collections/hu08/items/17090007) | HUC-8 |
| lower-willamette | Lower Willamette | [17090012](https://reference.geoconnex.us/collections/hu08/items/17090012) | HUC-8 |
| johnson-willamette | Johnson Creek-Willamette River | [1709001201](https://reference.geoconnex.us/collections/hu10/items/1709001201) | HUC-10 |
| slough-willamette | Columbia Slough-Willamette River | [1709001202](https://reference.geoconnex.us/collections/hu10/items/1709001202) | HUC-10 |
| columbia-slough | Columbia Slough | [170900120201](https://reference.geoconnex.us/collections/hu12/items/170900120201) | HUC-12 |
| multnomah-channel | Multnomah Channel | [1709001203](https://reference.geoconnex.us/collections/hu10/items/1709001203) | HUC-10 |
| tualatin-basin | Tualatin | [17090010](https://reference.geoconnex.us/collections/hu08/items/17090010) | HUC-8 |
| fanno-tualatin | Fanno Creek-Tualatin River | [1709001005](https://reference.geoconnex.us/collections/hu10/items/1709001005) | HUC-10 |
| clackamas-basin | Clackamas | [17090011](https://reference.geoconnex.us/collections/hu08/items/17090011) | HUC-8 |

**The trickiest pair:** slough-willamette (Columbia Slough-Willamette River, 1709001202, HUC-10) includes columbia-slough (Columbia Slough, 170900120201, HUC-12). The names look alike, but columbia-slough is a smaller unit inside slough-willamette, not a separate area next to it.

Only the units listed here are in the tree. Other HUC-8 units inside 1708 and 1709 (for example the Lewis or Cowlitz) are not included yet.

### Units that overlap the City of Portland

lower-columbia, columbia-clatskanie, salmon-columbia, willamette-basin, lower-willamette, johnson-willamette, slough-willamette, columbia-slough, multnomah-channel, tualatin-basin, fanno-tualatin (plus the three informal levels above them). No unit lies completely inside the city. clackamas-basin stays just outside the city limits (about 370 m).

## Maps

- [City of Portland](maps/regions-portland-rivers6-huc12-en.svg): only the units that overlap the City of Portland
- [Whole area](maps/regions-official-rivers6-huc12-en.svg): with the Willamette, Columbia, Clackamas, Tualatin, Multnomah Channel and Johnson Creek

![Regions that overlap the City of Portland](maps/regions-portland-rivers6-huc12-en.svg)

![All regions in the whole area](maps/regions-official-rivers6-huc12-en.svg)

Boundaries and river lines are simplified to keep the files small (about 50 KB), so small details near edges may be off.

## Loading the tree on a repeater

Connect to the repeater over USB serial (`region load` is interactive and doesn't work over remote admin). Run `region` first to see what is already registered, then paste:

```
region load
* F
  salmon-nation
    cascadia
      columbia-basin
        lower-columbia
          columbia-sandy
          columbia-clatskanie
            salmon-columbia
        willamette-basin
          upper-willamette
          middle-willamette
          lower-willamette
            johnson-willamette
            slough-willamette
              columbia-slough
            multnomah-channel
          tualatin-basin
            fanno-tualatin
          clackamas-basin

region save
```

- The empty line after `clackamas-basin` ends the input.
- If your repeater already has other regions (a city name, an airport code and so on), keep them: add those lines to the block above so they stay in the tree. Whether `region load` replaces or merges the existing tree isn't documented, which is why checking with `region` first matters.
- `* F` allows flooding for the whole tree, since child regions inherit it.
- columbia-slough is the 8th level counting from `*`. MeshCore allows up to 8 levels, so nothing more can be added below it.

### Tree or flat?

MeshCore can store regions as a tree, but in practice a flat list (every name directly under `*`, no parents) may be easier to manage. The tree can stay in people's heads as a way to think about the names. A tree on the repeater mainly helps if you often change settings for a whole branch at once, and most people probably won't. A flat version:

```
region load
* F
  salmon-nation
  cascadia
  columbia-basin
  lower-columbia
  columbia-sandy
  columbia-clatskanie
  salmon-columbia
  willamette-basin
  upper-willamette
  middle-willamette
  lower-willamette
  johnson-willamette
  slough-willamette
  columbia-slough
  multnomah-channel
  tualatin-basin
  fanno-tualatin
  clackamas-basin

region save
```

## A note on older HUC numbers

Some older documents (for example an EPA list from 2015) use earlier numbering inside 17090012, where 1709001202 was Scappoose Creek and 1709001203 was Columbia Slough/Willamette River. This proposal uses the current USGS WBD numbering.

## Sources

- Watersheds: USGS Watershed Boundary Dataset (WBD), via https://reference.geoconnex.us/ , retrieved 2026-12-21
- River lines: geoconnex mainstems (reference.geoconnex.us)
- City of Portland boundary: City of Portland (PortlandMaps, built from Metro RLIS), data updated 2026-11-11
- MeshCore region commands: https://docs.meshcore.io/cli_commands and https://blog.meshcore.io/2026/01/20/region-filtering

## License

This proposal (text, tables and maps) is released under CC0 1.0 Universal. Use it freely, no credit needed.
