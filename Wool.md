

### Data Storage

The wool size data for each sheep entity is tracked in two formats in EvolvingSheepEntity. The first is Minecraft's unique NBT file format, which is really just long-term storage and only used when exiting/re-entering the game or leaving a chunk and coming back later. For this, a byte version of the woolID was injected into the read/writeNBT methods of SheepEntity. The second storage device is the DataTracker object, which has more frequent use and is slightly more complex as a result. A wool DataTracker was also injected into SheepEntity, but access methods setWool and getWool are non-injecting and are used to store and read info from the DataTracker in byte form, in a very similar manner to how the color is tracked (see SheepEntity.class methods getColor, setColor, isSheared, setSheared as examples).

Wool data tracker byte key:

_000_1 **0011**

_Currently no purpose _ |  Sheared (1=True 0=False)  |  **Wool type id (currently only 0-3)**
Thus an operation such as b & 240 will only show the values of the first four bits, while b & 15 will only show the values of the last four bits.

