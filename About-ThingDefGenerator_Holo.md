[ThingDefGenerator_Holo](https://github.com/Carnagion/HoloFauna/blob/main/Source/HoloFauna/HoloFauna/HarmonyPatches/ThingDefGenerator_Holo.cs) is the class that handles most of the holographic animals' automatic generation. It contains the methods that check for existing holographic animals, generate new `ThingDef`s and `PawnKindDef`s, and apply mod integrations.

The process can be summarised as follows:
- Check for specific mods and create a list of `Type`s to use later
- Create lists of `ThingDef`s and `PawnKindDef`s for which holographic counterparts have to be generated, and exclude those which already have holographic counterparts, or are disabled in mod settings
- For each `ThingDef` and `PawnKindDef` in the above lists, generate a new holographic counterpart following a base template, apply the necessary mod integrations (if any), and add the generated defs to the def database
- Add all auto-generated holographic `PawnKindDef`s to the holographic life core's spawnable creatures list


