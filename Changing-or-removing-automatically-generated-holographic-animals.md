Due to how `ThingDefGenerator_Holo` works and when it executes, it is not possible to change or remove auto-generated holo animals via xml. It is, however, possible to perform changes to the desired animal from the list of holo animals to generate using C# and a few Harmony patches.

## Examples:

The following is a postfix method that prevents holographic thrumbos from being generated. This needs to be executed as a Harmony patch. More information can be found on [Harmony's documentation website](https://harmony.pardeike.net/articles/intro.html).
```csharp
public static void Prefix_HoloCounterpartsToGenerate() //method name not important; just needs to execute right after HoloCounterpartsToGenerate()
{
    HoloFauna.ThingDefGenerator_Holo.holoThingDefsToGenerate.Remove(ThingDef.Named("HoloFauna_HoloThrumbo"));
    HoloFauna.ThingDefGenerator_Holo.holoKindDefsToGenerate.Remove(PawnKindDef.Named("HoloFauna_HoloThrumbo"));
}
```