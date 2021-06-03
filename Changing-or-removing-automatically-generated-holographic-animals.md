The mod settings menu has an option to disable individual auto-generated holographic animals from the game. This can be used to remove them. It is not recommended to remove auto-generated holographic animals through Harmony patches or other external methods.

As for changing their properties, it is not possible through xpath patching since [ThingDefGenerator_Holo](https://github.com/Carnagion/HoloFauna/blob/main/Source/HoloFauna/HoloFauna/ThingDefGenerator_Holo.cs) runs after all patches and xml data has been loaded. It is, however, possible to perform changes to the desired animal using C# and a few Harmony patches.

## Examples ##

The following code can be run as a pass-through postfix using Harmony, to patch `ImpliedHoloAnimalKindDefs()` and remove holographic thrumbos.

```csharp
//method and parameter names do not matter; it only needs to be run as a pass-through postfix to ImpliedHoloAnimalKindDefs()
public static IEnumerable<PawnKindDef> Postfix_ImpliedHoloAnimalKindDefs(IEnumerable<PawnKindDef> existingHoloKindDefs)
{
    IEnumerable<PawnKindDef> newHoloKindDefs = existingHoloKindDefs;
    newHoloKindDefs.RemoveAll(holoKindDef => holoKindDef.defName == "HoloFauna_HoloThrumbo");
    foreach (PawnKindDef holoKind in newHoloKindDefs)
    {
        yield return holoKind;
    }
}
```