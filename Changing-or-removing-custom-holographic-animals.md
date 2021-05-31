In most cases, custom holographic animals would be added via xml or xpatch patching. Regular patch operations (`PatchOperationRemove`, `PatchOperationAdd`, etc) will suffice if you need to change any of their properties or remove them entirely.

## Some things to watch out for:

- Removing a custom holographic animal via xpath patching will allow HoloFauna to automatically generate one in its place.
- When removing a custom holo animal, ensure that it is also removed from the holographic life core's spawnable creatures list to prevent any errors.

## Examples:

The following example removes holo boomalopes.
```xml
<Patch>
    <Operation Class="PatchOperationRemove">
        <xpath>/Defs/ThingDef[defName="HoloFauna_HoloBoomalope"]</xpath>
    </Operation>

    <Operation Class="PatchOperationRemove">
        <xpath>/Defs/PawnKindDef[defName="HoloFauna_HoloBoomalope"]</xpath>
    </Operation>
</Patch>
```