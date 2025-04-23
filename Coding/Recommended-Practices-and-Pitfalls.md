# Known Issues
These are some code features and techniques that may seem useful for code mods, but that can cause various issues if used (usually related to cross-platform compatibility).

## [`IntPtr` "base.base." hack :link:](https://stackoverflow.com/a/32562464)
This is a hacky way to call a "base base method", for use in `override` methods where skipping the direct `base.` method call is desired. (f.e. when inheriting from a vanilla class).  
**This crashes on MacOS for unknown reasons.**

The recommended practice is to make use of the `MonoModLinkTo` attribute as shown [here :link:](https://github.com/EverestAPI/ExampleMod/blob/8c0b712816d3e9423862cd1a0edf2ded48f7b9c6/Examples/ExtendingVanilla.cs#L21-L30)

## [`DynamicData` :link:](https://github.com/MonoMod/MonoMod/blob/master/MonoMod.Utils/DynamicData.cs) on [`struct` :link:](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/struct) with getters
Creating a `DynamicData` instance with a struct containing getters/properties will throw a `System.InvalidProgramException` on mono, this might be a [MonoMod bug :link:](https://github.com/MonoMod/MonoMod/issues/84).

Until it gets fixed, you need to use [reflection :link:](https://learn.microsoft.com/en-us/dotnet/api/system.reflection) to access the members.

Just Don't Use Them™