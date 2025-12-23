[Asset bundles][asset-bundles] are Unity's recommended way to ship assets that you use in your game. They have some advantages over loading texture files directly:
* They have compression included automatically, so they are smaller on disk.
* They can be loaded off the main thread so you can avoid lag when textures are loaded.

Any mod that uses KSPTextureLoader to load its textures will automatically support loading them through asset bundles. The goal of this page is to show you how to package your textures and what configs you need to set up in order to get them imported into KSP.

Want to learn how to build asset bundles? Check out [Building Asset Bundles](./Building-Asset-Bundles).

> [!NOTE]
> KSPTextureLoader is used by these mods:
> * Kopernicus
> * Support for parallax continued is in the works.
>
> Any mod not listed here will likely not support using asset bundles for textures.

[asset-bundles]: https://docs.unity3d.com/2019.4/Documentation/Manual/AssetBundlesIntro.html

## Prerequisites
Follow the guide at [Building Asset Bundles](./Building-Asset-Bundles) in order to pack your textures into asset bundles.

## Configuring Asset Bundles
KSPTextureLoader follows a system where asset bundles are registered for directories under GameData. How this works is that you register if for a directory, say `MyMod/Textures` and then any requests for textures under `MyMod/Textures` will automatically look in your asset bundle.

To register an asset bundle for a directory do
```c
@KSPTextureLoader
{
  AssetBundle
  {
    prefix = MyMod/Textures
    bundle = MyMod/my-mod-textures.unity3d
  }
}
```

This is meant to be pretty flexible. You can register multiple asset bundles for a single directory and you can also register them within a more specific directory (e.g. you could have one asset bundle for all of `MyMod/` and then more specific ones for each planet at `MyMod/Planets/<Planet>`). Asset bundles registered for more specific directories will be checked first, followed by less specific ones, and then followed by textures on disk.

> [!NOTE]
> The prefix doesn't change what path is used to load the asset from the bundles.
>
> If a mod is loading `MyMod/Planets/blah.dds` and there are asset bundles registered for `MyMod` and `MyMod/Planets` then the texture
> loader will look for
> * An asset called `MyMod/Planets/blah.dds` in the asset bundle for `MyMod/Planets`
> * An asset called `MyMod/Planets/blah.dds` in the asset bundle for `MyMod`
> * A file on disk at `MyMod/Planets/blah.dds`
