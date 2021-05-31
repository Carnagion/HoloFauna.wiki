Due to how [ThingDefGenerator_Holo](https://github.com/Carnagion/HoloFauna/blob/819f3615d8bdfa03471a142abcdfe3bb6fcdd2ad/Source/HoloFauna/HoloFauna/ThingDefGenerator_Holo.cs) works and when it executes, it is not possible to change or remove auto-generated holo animals via xml. It is, however, possible to perform changes to the desired animal using C# and a few Harmony patches.

## Examples:

The following is a postfix method that prevents holographic thrumbos from being generated. This needs to be executed as a Harmony patch. More information can be found on [Harmony's documentation website](https://harmony.pardeike.net/articles/intro.html).
```csharp
public static void Postfix_HoloCounterpartsToGenerate() //method name not important; just needs to execute right after HoloCounterpartsToGenerate()
{
    HoloFauna.ThingDefGenerator_Holo.holoThingDefsToGenerate.Remove(ThingDef.Named("Thrumbo"));
    HoloFauna.ThingDefGenerator_Holo.holoKindDefsToGenerate.Remove(PawnKindDef.Named("Thrumbo"));
}
```