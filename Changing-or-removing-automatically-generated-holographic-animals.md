The mod settings menu has an option to disable individual auto-generated holographic animals from the game. This can be used to remove them. It is not recommended to remove auto-generated holographic animals through Harmony patches or other external methods.

## Changing the properties of auto-generated holographic animals ##

Due to how [ThingDefGenerator_Holo](https://github.com/Carnagion/HoloFauna/blob/main/Source/HoloFauna/HoloFauna/ThingDefGenerator_Holo.cs) works and when it executes, it is not possible to change or remove auto-generated holo animals via xml. It is, however, possible to perform changes to the desired animal using C# and a few Harmony patches.