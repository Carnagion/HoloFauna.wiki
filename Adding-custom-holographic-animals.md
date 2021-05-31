Since [ThingDefGenerator_Holo](https://github.com/Carnagion/HoloFauna/blob/819f3615d8bdfa03471a142abcdfe3bb6fcdd2ad/Source/HoloFauna/HoloFauna/ThingDefGenerator_Holo.cs) runs just before other `DefGenerator` classes, anything from a mod's xml files would already be loaded and patches would already be applied. This makes it possible to add custom holographic animals via xml.

Before generating holographic counterparts, a [list of animals to exclude is created](https://github.com/Carnagion/HoloFauna/blob/ca9d5f0c3cd2f9773394d48601db5cf9af3e3ace/Source/HoloFauna/HoloFauna/ThingDefGenerator_Holo.cs#L39).
This essentially includes going through each animal in the def database, checking whether an animal with the `"HoloFauna_Holo"` prefix + its `defName` exists, and whether it is a holographic animal itself. Animals that already have a holographic counterpart or are holographic animals themselves will be excluded from the auto-generation process.

## Some things to watch out for:

- Any custom holographic animals *must* follow the `defName` conventions outlined above, otherwise it will not be recognised as a holo animal, which can lead to copies of the animal or weird names, such as "holo holo animal".
- Mod integrations do not apply to custom holographic animals. This is an intentional feature, since the idea is that custom holographic animals are not touched by any of the code. Xpath patching can be used to accomplish mod integrations with custom holo animals.
- Mod settings do not apply to custom holographic animals. Again, intentional feature. Since the only setting at the moment is colour, it is very easy to just edit the colour properties in HoloFauna's mod files.

## Examples:

See [Races_Animal_Holo.xml](https://github.com/Carnagion/HoloFauna/blob/ca9d5f0c3cd2f9773394d48601db5cf9af3e3ace/Defs/ThingDefs_Races/Races_Animal_Holo.xml), [Patches_VanillaExpanded.VAEAU.xml](https://github.com/Carnagion/HoloFauna/blob/ca9d5f0c3cd2f9773394d48601db5cf9af3e3ace/Patches/Patches_VanillaExpanded.VAEAU.xml), and [Patches_OskarPotocki.VanillaFactionsExpanded.Core.xml](https://github.com/Carnagion/HoloFauna/blob/ca9d5f0c3cd2f9773394d48601db5cf9af3e3ace/Patches/Patches_OskarPotocki.VanillaFactionsExpanded.Core.xml). These add holo boomalopes, holo boomrats, and holo boombats, along with the relevant patches and mod integrations.