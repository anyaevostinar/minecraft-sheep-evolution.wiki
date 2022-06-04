This mod introduces a variation in wool sizes, departing from the native dichotomy in wool states (wool and sheared). While shearing remains possible for sheep with wool (see `isShearable` in EvolvingSheepEntity), three new states have been introduced:  thick wool, thin wool, and no wool. Each sheep is assigned one of these states upon instantiation, and its state is reflected in its wool appearance and how it interacts with temperature. Below are some details as to how this works.

### WoolType

To enable variation and tracking of wool size, each EvolvingSheepEntity is assigned a WoolType object, in which each wool size has its own woolID (currently 0-3). WoolType is largely based on a native Minecraft structure that handles the color of wool, namely DyeColor. The WoolType object allows other files to access information about the wool of a particular sheep in a quick and structured manner, which becomes important in the modeling/rendering process.

### Data Storage

The wool size data for each sheep entity is tracked in two formats in EvolvingSheepEntity. The first is Minecraft's unique NBT file format, which is really just long-term storage and only used when exiting/re-entering the game or leaving a chunk and coming back later. For this, a byte version of the woolID was injected into the `read/writeNBT` methods of SheepEntity. The second storage device is the DataTracker object, which has more frequent use and is slightly more complex as a result. A wool DataTracker was also injected into SheepEntity, but access methods `setWool` and `getWool` are non-injecting and are used to store and read info from the DataTracker in byte form, in a very similar manner to how the color is tracked (see SheepEntity.class methods `getColor`, `setColor`, `isSheared`, `setSheared` as examples).

### Inheritance

The `passGenes` method in EvolvingSheepEntity works extensively with the woolIDs of the two parents to randomly determine what woolId the child will inherit. Through pretty simple math and randomization, the child has a 20% chance of inheriting the WoolType of either one of its parents respectively, a 50% chance of getting something between them, and a 10% chance of a "mutation" (predicated on the possibility of these options given differences or lack thereof between the parents' WoolTypes).

### Model/Render Hierarchy

What follows is one of the most complex features of this mod. Establishing different wool appearances for sheep is no simple matter, and one that requires the extension or modification of a large number of files. 