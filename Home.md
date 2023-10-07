# Welcome to the Gate-Dialing-System (GDS) Wiki
## How To Use GDS:
GDS is a two-part system that requires the ``Client Interface`` and ``Gate Computer`` modules. The Client Interface module is designed for tablets, but can also be used on a regular computer, and the Gate Computer module is responsible for executing commands from an authorized Client Interface module.

## Client Interface:
The Client Interface is a simple program with two lists (Database and Nearby), a command bar, and an output window. The Database list shows all known addresses, while the Nearby list displays all available GDS-controlled stargates. To dial a nearby stargate to another address, select the desired stargate from the Nearby list and the desired address from the Database list, then click Dial. To close a gate, select the desired gate from the Nearby list and click Close.

To see nearby GDS-controlled stargates, click the Scan button. This will ping nearby Gate Computer modules and return the address (MW, PG, and UN) of the gate it is connected to, which will appear in the Nearby list. If the address already exists, it will be updated with any new information, otherwise it will be automatically generated with the name of the wireless card associated with the address. It is recommended to use the rename command to update automatically generated addresses.

To install GDS, use the following command on an OpenOS computer with an internet card: ``pastebin run Z0KxGjih`` and follow the installation instructions. To run GDS (Client Interface or Gate Computer module), simply type ``gds`` in the command line.

## GDS Client Interface Tablet:
To use GDS on a tablet, a Tier 2 Hard Drive with OpenOS installed is required. A Tier 3 APU is recommended, but the tablet can also work with Tier 2 components such as a Tier 2 GPU and CPU. The tablet also requires a Wireless Card, Internet Card (use card capacity upgrade), and at least one Tier 2 or 2.5 Memory stick (two 2.5 sticks is recommended). Don't forget to include a keyboard if desired.

## GDS Gate Computer:
The Gate Computer module requires at least Tier 2 components (and OpenOS), but Tier 3 is recommended for faster dialing. The Gate Computer requires one Tier 2 memory stick. A Tier 2 wireless card is also required. Once the autostart feature has been enabled, the Gate Computer will no longer require a GPU. Simply turn on the computer and the module will run. Multiple IDC support has not been finished yet, it's recommended to use the Stargate on automatic mode. In the future, IDCs will need to be added manually to the ``/gds/settings.lua`` file.

## Command Bar:
To run a command, the prefix must be entered. Multiple commands can be run in sequence (e.g. ;close HomeGate ;dial HomeGate Homiesbase). In the future, the prefix will be customizable. **Note:** that names/glyphs with spaces must replace the spaces with underscores. Glyphs and entry names have partial recognition and are not case sensitive. 

**When entering names in the command bar, replace any spaces with an underscore (`_`) character**. For example, instead of entering "Leo Minor," enter "Leo_Minor."
### Commands
* ``clear/clr/cls`` | clears the output window
* ``dial/d name/index name/index`` | dials from gateA to gateB
* ``add entry/address/adrs name/index MW/UN/PG glyph1 glyph2 glyph3 ...`` | adds or overwrites an entry by name or by index. requires at least 6 valid glyphs, Point of Origin not required.
* ``add idc name/index IDC Key`` | adds or overwrites an IDC value of an entry, resulting in ``entry.IDCs[key] = IDC``. If the key is left blank, the key will be the username of the user that entered the command. When using the dial button, the IDC attached to the user (if present) will be sent. 
* ``set entry name/index iris on/off/toggle`` | controls the iris if you have a matching IDC for the gate in question
* ``delete/del/remove/rmv name/index`` | deletes entry by name or index
* ``move name/index index`` | moves entry by name or index to new index
* ``swap name/index name/index`` | swaps the two entries positions in the list if they exist
* ``rename name/index name`` | renames a given entry by name or index to the provided name
* ``edit entry name/index MW/PG/UN`` | prefills the add entry command with the existing glyph set of the entry specified for modification and overwriting
* ``import ags`` | if the /ags/gateEntries.ff file exists, all non-duplicate entries will be imported into the GDS database
* ``set speed number/normal`` | sets the GDS configuration for desired dial time (not always achievable) to the value specified (cannot be lower than 0) or normal (normal = 10 seconds)
* ``set range/radius int`` | sets the GDS configuration range for wireless communication
* ``set port/channel int`` | sets the GDS configuration for the network port (only for advanced users)