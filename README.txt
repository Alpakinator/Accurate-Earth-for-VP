Accurate Earth for Vox Populi
=============================

The real Earth as a Vox Populi map, built from measured data, on the Miller projection.
It is a map script: pick "Accurate Earth for VP" as the map type in the normal game setup.

  Accurate Earth    180 x 90 (16,200 plots). Works with the 32-bit game and with the 64-bit patch
                    (VP64), on the unmodified game exe.

Install, either way:
  - The Vox Populi Launcher: download it from the launcher's list of mods (under Map), tick it
    among your mods, and play - through the Mods menu or baked into a modpack, which lists the map.
  - By hand: put this folder into Documents/My Games/Sid Meier's Civilization 5/MODS and tick it
    in the Mods menu with Community Patch and Vox Populi (it depends on both, so the game ticks
    them too); or copy Mapscripts/AccurateEarth.lua into
    Documents/My Games/Sid Meier's Civilization 5/Maps to use it with a modpack.
  Use one of them: the script in Maps and the mod together list the map twice.
Requires (1) Community Patch and (2) Vox Populi 5.5. The map is the grid: the world size you pick
does not change it, it only sets the default number of civilizations and the usual size rules.
Huge is the natural choice.


WHY 180 x 90
------------
Measured in the game on 2026-12-01 (game exe build of 2026-11-19, Vox Populi 5.5, VP64 0.1b6):

- The game exe keeps its plot overlay in a table of 32,768 cells and walks it width x width. A map
  181 plots wide fits (32,761); from 182 on, clearing the hex highlights and the fog-of-war reset
  write past the table into the engine's event lists. Every wider map tested (200 to 254 wide)
  crashed the exe, on leaving the game or in play. The 64-bit patch does not change this: it is the
  exe's own code.
- Loading also overflows the exe's 1 MB stack somewhere between 20,000 and 21,600 plots.
- So 180 x 90 is the largest 2:1 map that is sound on this exe, 32-bit or 64-bit.
- The 64-bit patch loses the grid size and wrap a map script gives (GetMapInitData), with Lua's
  debug library on or off; the script works round that itself (see the comment at its top).
  Checked in a normal game on 2026-12-01: 180 x 90 arrives.


THE MAP
-------
Projection: Miller's, the world map of atlases and classrooms. Longitude is uniform and
the map wraps east-west; parallels and meridians are straight lines, and the map runs from 56 S
(Cape Horn) to 74 N, where Miller's own proportions fill the 2:1 grid, so no shape is stretched
either way. Europe, the Mediterranean and the north keep their shapes; as on any
world map, the far north is drawn larger than its true area. Antarctica and the high Arctic islands
(Svalbard, northern Greenland) are left off; the seam runs through the Bering Strait.

Everything on the map comes from data:

  land, hills, mountains     ETOPO 2022 one arc-minute surface (NOAA NCEI). A plot is land from a
                             40 % share of real land; hills and mountains by the roughness of the
                             real ground inside the plot. Mountains stand as ranges: a high plateau
                             (Tibet, the Altiplano: land above 3,000 m that is not ice sheet) is
                             hills with ranges on it, and no unbroken range is longer than eight
                             plots, so every range has passes. Rugged country keeps flat land only
                             in its valleys (the Vale of Kathmandu), never on its shoulders. No
                             start is walled in: where the ranges would shut a start off from its
                             land (Marrakech, between the sea and the Atlas), the mountain that
                             opens the way becomes hills.
  small islands              Natural Earth 10m land and minor islands. An island of a fifth of a
                             plot or more always gets a plot. A sea plot that holds 150 km2 of real
                             island land becomes a one-plot island if it is out at sea (no land
                             within two plots), 1,000 km2 if near a coast; islands never touch one
                             another, so Polynesia, Micronesia and the Antilles are a scatter of
                             specks (Easter Island and Tonga are on the map; Pitcairn, Bermuda and
                             lone atolls are too small).
  lakes                      Natural Earth 10m. A lake of a fifth of a plot or more gets a plot,
                             the same bar as islands (Vänern, Issyk-Kul, Reindeer Lake). Reservoirs
                             are left out (modern dams over river valleys), and so are Australia's
                             salt lakes (Eyre, Torrens: playas, dry in most years). Lake Texcoco,
                             drained since, is on the map as Tenochtitlan knew it: one plot of the
                             Valley of Mexico, the Aztecs' start beside it.
  rivers                     HydroRIVERS (WWF HydroSHEDS): the world's rivers traced from elevation
                             data, each stretch knowing the stretch it flows into, so every river
                             flows the way it really does and joins the river it really joins.
                             Drawn: every river that at its mouth carries 2,000 m3/s or drains
                             500,000 km2 (the Rhine by its water, the Rio Grande and the Orange by
                             their basins), from where it drains a third of its basin (150,000 km2
                             for the giants); and every river draining 5,000 km2 that passes within
                             10 km of a real capital, from a little above the city to its mouth
                             (the Orkhon at Karakorum, the Tiber, the Thames, the Moskva, the
                             Potomac). So 83 of the 163 starts stand on a river, as their real
                             cities do. Each river is laid along the plot edges nearest its real
                             course, and the build checks that 55 named rivers reach the sea at
                             their real mouths (the Dnipro the Black Sea, the Zambezi the Indian
                             Ocean, the Yamuna the Bay of Bengal with the Ganges). The network is
                             kept in the one shape the game can draw (no loops, no forks
                             downstream, every river ends at water and never runs on past it):
                             anything else hangs the game. So a river that really ends in the
                             desert (the Tarim) is left out, and one whose real lake is too thin
                             for the grid (Baikal) runs on past it to the sea its water reaches.
                             The White Nile leaves from the Lake Victoria wonder's plot.
                             The Thames is laid by hand: on this grid London is a plot from the
                             sea and the river too short to lay from its course, so it runs due
                             east along London's north side to the sea, and London starts on the estuary
                             plot, at the line its true point lies on.
  terrain and features       Terrain is the real Koeppen-Geiger climate of 1991-2020 (Beck et al.
                             2023, Scientific Data 10:724, 0.1 degree), each class turned into
                             terrain by Climatic's table: EF snow; ET and the subarctic Dfc, Dfd,
                             Dsc, Dsd, Dwc, Dwd tundra (with forest, the taiga); BW desert; BS,
                             the tropics and the dry-summer climates (Cs, Dsa, Dsb) plains; the
                             rest grassland. A plot takes the terrain covering most of its land.
                             Tundra with no month above 10 C and its coldest month below 0 C is
                             snow too: the high Arctic, not the Andes' mild Altiplano.
                             Forest and jungle follow the potential natural vegetation (Ramankutty
                             and Foley 1999: what grew there before farming) and the ERA5
                             1991-2020 climate.
  coast                      the shelf near land: a sea plot up to three plots out is coast when
                             at least 15 % of it is shallower than 200 m or its mean depth is above
                             500 m (a little looser than geology, so the coast reaches about as far
                             out as on Vox Populi's own maps, for early ships)
  atolls                     21 real atoll groups (Maldives, Chagos, Marshalls, Tuamotus and others)
  marsh, oases               real wetlands and oases, from a hand-made list
  natural wonders            all seventeen at their real sites
  polar ice                  the outermost sea rows at the top and bottom of the map

The shares of hills, forest, jungle, marsh and river-side land were tuned to sit inside the
range of Vox Populi's own Huge maps (Continents, Pangaea), so the game's balance
assumptions hold. Rules of geography are enforced on every size: the Kra Isthmus is land;
Britain, Ireland, Japan, Sumatra, Java, Sri Lanka and Madagascar are islands; the Channel, the
Strait of Gibraltar, the Baltic straits, the Red Sea and the Persian Gulf are open; the Caspian is
closed. Malta is added by hand: it lies too close to Sicily for the small-islands rule, and Valletta
starts there. So is the Gulf of Riga: too little of its plot is sea for the land rule, and Riga is
its port. Every real landmass is one piece however thin the grid draws it (Java, Sakhalin, the
Alaska Peninsula). Each build is checked on the map a game really makes: no sea is cut off from
the ocean but the Black Sea and the Caspian, 35 named seas (the Adriatic, the Aegean, the Baltic
and so on) are open water, and every civilization and city state starts on dry land, with its
units, on the landmass of its real city.

Three canals are a single land plot between two seas, with no other passage near: Suez (the
Mediterranean and the Red Sea), the Bosporus (the Black Sea and the Aegean) and Panama (the
Caribbean and the Pacific; the Americas are joined). A city, fort or citadel on the plot lets
ships through. Constantinople starts on the Bosporus plot, so Byzantium (or the Ottomans, without
Byzantium) found the canal city; that start is never moved.


MAP OPTIONS
-----------
  Resources            Vox Populi's own setting (Sparse ... Strategic Balance).

  Start Locations      True Start Locations (default): every civilization and city state starts on
                       the plot of its real capital. Where capitals crowd (Europe with many
                       civilizations) they are eased apart by the smallest moves that keep the
                       founding gap (three empty plots between a major civilization and any other
                       start): over their own land, never across water or mountains, within their
                       own country (today's borders) where it has room, on the coast if they began
                       there (and inland if they did: Berlin), on a river if they began on one
                       (Warsaw on the Vistula), and keeping their arrangement (Venice stays north of Rome). The
                       same civilizations always get the same plots, whichever one you play and
                       whatever the game's seed. City states are then eased the same way among
                       the capitals
                       (five empty plots from a capital, two more than capitals keep from each
                       other: a city state squeezed among capitals takes the land they need, and
                       the game's AI walks its first settler away from a cramped start; two from
                       another city state). A city
                       state with no room near home (Florence beside Rome and Venice) is swapped
                       for an unused one of the same kind whose home is free (Samarkand, Bogota),
                       by the game's own rules for choosing city states; every machine in a
                       multiplayer game makes the same swap. Bucharest is swapped whenever the
                       Huns are in the game. Lua.log lists every move and swap.
                       Venice always keeps its true plot, so Rome's scouts can leave Italy
                       northwards; Austria and the Huns ease round it. The Huns, whose court
                       no one has found, start in Transylvania, so Austria keeps a plot by
                       Vienna. Denmark starts on Jutland's north tip (the grid's Jutland is
                       one plot, and Copenhagen's plot is sea) and Sweden on the mainland by
                       Stockholm; both keep their plots in crowded games.
                       When Byzantium is in the game it keeps Constantinople and the Ottomans
                       start at Ankara instead (their first city is still named by the game's
                       own list).
                       Balanced (Vox Populi): Vox Populi chooses the starts as on any map.

  Resource Placement   Vox Populi (default): resources are placed by Vox Populi's own
                       AssignStartingPlots, as on its other maps. Then the bonus and strategic
                       resources are scaled to Vox Populi's amounts per plot (land resources per
                       land plot, sea resources per coast plot), measured on Continental Drift,
                       Huge at 130 % size (159 x 100), much more land: Earth's terrain would
                       otherwise give half the cattle, a third of the rice, too many sheep and too
                       little oil and stone. Nothing is removed or added within three plots of a start.
                       Luxuries are left as Vox Populi placed them (the same number per game as on
                       Continental Drift). Realistic: the same amounts, in real places. After Vox
                       Populi has placed everything, each copy standing outside the regions where
                       that resource really occurs is moved into them (oil to the Gulf, Siberia,
                       Texas; silk to China; maize to the Americas). A civilization's own luxury
                       is chosen from what really occurs around its capital. Some civilizations
                       end up rich and others poor, as in history.

  Natural Wonders      All, at their real sites (default), or Vox Populi's usual number of them.

Works with the standard 22-civilization game and with the 43 Civs DLL: the script reads who is
in the game and has true start plots for all 43 civilizations and all 120 city states.


NOTES
-----
- The game treats latitude as a straight line in map rows. The script sets the two ends of that
  line so it fits the map's real latitudes within 1.5 degrees up to 45 N and S; rice and maize
  therefore stop where they really do.
- Search Lua.log for "True Earth" to see what the script did in a game.
- The script is generated. To change the map, edit the data and lists in the true-earth-vp
  project and rebuild; do not edit the big string in the Lua file.

Credits: map and code by Alpakinator. Data: NOAA NCEI (ETOPO 2022), Natural Earth, SAGE /
Ramankutty and Foley (potential vegetation), Copernicus Climate Change Service (ERA5),
Beck et al. (Koeppen-Geiger), WWF HydroSHEDS (HydroRIVERS).

This product, Accurate Earth for VP, incorporates data from the HydroSHEDS version 1 database
which is (c) World Wildlife Fund, Inc. (2006-2022) and has been used herein under license. WWF has
not evaluated the data as altered and incorporated within Accurate Earth for VP, and therefore gives
no warranty regarding its accuracy, completeness, currency or suitability for any particular
purpose. Portions of the HydroSHEDS v1 database incorporate data which are the intellectual property
rights of (c) USGS (2006-2008), NASA (2000-2005), ESRI (1992-1998), CIAT (2004-2006), UNEP-WCMC
(1993), WWF (2004), Commonwealth of Australia (2007), and Her Royal Majesty and the British Crown and
are used under license. The HydroSHEDS v1 database and more information are available at
https://www.hydrosheds.org.
Lehner, B., Verdin, K., Jarvis, A. (2008): New global hydrography derived from spaceborne elevation
data. Eos, Transactions, AGU, 89(10): 93-94. Lehner, B., Grill, G. (2013): Global river hydrography
and network routing. Hydrological Processes 27(15): 2171-2186.
