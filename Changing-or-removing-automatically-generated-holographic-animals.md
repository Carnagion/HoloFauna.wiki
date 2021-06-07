The mod settings menu has an option to disable individual auto-generated holographic animals from the game. This can be used to remove them. It is not recommended to remove auto-generated holographic animals through Harmony patches or other external methods.

As for changing their properties, it is not possible through xpath patching since [ThingDefGenerator_Holo](https://github.com/Carnagion/HoloFauna/blob/main/Source/HoloFauna/HoloFauna/HarmonyPatches/ThingDefGenerator_Holo.cs) runs after all patches and xml data has been loaded. It is, however, possible to perform changes to the desired animal using C# and a few Harmony patches.

## Examples ##

The following code can be run as a pass-through postfix using Harmony, to patch `ImpliedHoloAnimalThingDefs()` and make holographic thrumbos have a movement speed of 10.

```csharp
//method and parameter names do not matter; it only needs to be run as a pass-through postfix to ImpliedHoloAnimalThingDefs()
public static IEnumerable<ThingDef> Postfix_ImpliedHoloAnimalThingDefs(IEnumerable<ThingDef> existingHoloThingDefs)
{
    IEnumerable<ThingDef> newHoloThingDefs = existingHoloThingDefs;
    foreach (ThingDef holoThing in newHoloThingDefs)
    {
        if (holoThing.defName == "HoloFauna_HoloThrumbo")
        {
            holoThing.statBases.Find(statModifier => statModifier.stat == StatDefOf.MoveSpeed).value = 10f;
        }
        yield return holoThing;
    }
}
```