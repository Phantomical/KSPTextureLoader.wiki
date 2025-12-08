[Asset bundles][asset-bundles] are Unity's recommended way to ship assets that you use in your game. They have some advantages over loading texture files directly:
* They have compression included automatically, so they are smaller on disk.
* They can be loaded off the main thread so you can avoid lag when textures are loaded.

Any mod that uses KSPTextureLoader to load its textures will automatically support loading them through asset bundles. The goal of this page is to show you how to package your textures and what configs you need to set up in order to get them imported into KSP.

> [!WARNING]
> I haven't landed support for KSPTextureLoader anywhere yet. At the moment using asset bundles will require a custom fork of Parallax Continued and Kopernicus.

[asset-bundles]: https://docs.unity3d.com/2019.4/Documentation/Manual/AssetBundlesIntro.html

## Prerequisites
Before starting you will need:
* Your textures, in a release-ready format (i.e. DDS).
* Unity Editor 2019.4.18f1.

## Building Asset Bundles
1. Create a Unity project (or use an existing one)
2. Install <https://github.com/Phantomical/KSPTextureBundler> by following the instructions on the linked page.
3. Import your textures and configure your generated asset bundles (again, see the linked instructions).
4. Build your asset bundles.

> [!WARNING]
> Take care when deciding on your asset bundle names. Unity doesn't allow multiple asset bundles with the same name to be loaded at once, 
> so if your asset bundle name conflicts with that of another mod then users will run into errors when both are installed.
> 
> The easiest way to avoid this being an issue is to just stick your mod name at the start of the asset bundle name. So if your planet
> pack is called `MyPlanetPack` then name your asset bundle `my-planet-pack-textures.unity3d` instead of `textures.unity3d`.

Depending on what mod will be using the textures there are some other things you need to do:
### Kopernicus
Any textures that are intended to be used by Kopernicus **must** have the "Read/Write Enabled" property set to true. In the unity editor the texture import settings should look something like this

<img width="852" height="233" alt="image" src="https://github.com/user-attachments/assets/0499132d-b3d2-4149-845f-cd0a19b52885" />

If you don't do this then PQS (the terrain system) won't actually be able to read from any of the textures.

## Loading Textures From Your Asset Bundle
To make it so that your asset bundle is used you will need to define an `ImplicitBundle` config. Doing so looks like this:
```c
@KSPTextureLoader
{
  ImplicitBundle
  {
    prefix = MyPlanetPack
    bundle = MyPlanetPack/my-planet-pack-textures.unity3d
  }
}
```
Now, when a texture under `MyPlanetPack` in GameData is loaded the loader will also check `my-planet-pack-textures.unity3d` for that texture. You can have multiple implicit bundles for the same directory. If the texture doesn't exist in one then the loader will keep looking in others, or it will look for a file on disk.

Here's an example to show how this works. Let's say we have a texture at `MyPlanetPack/PluginData/Blorb/blorb-color.dds`. When the loader goes to load this texture it will look at:
1. Any implicit bundles configured for `MyPlanetPack/PluginData/Blorb`
2. Any implicit bundles configured for `MyPlanetPack/PluginData`
3. Any implicit bundles configured for `MyPlanetPack`
4. The file on disk at `MyPlanetPack/PluginData/Blorb/blorb-color.dds`

The nice thing about this system is that you can change your mod to use asset bundles and any downstream mods that happen to use your textures will continue to just work, without having to worry about the fact that those textures are now being loaded from an asset bundle.

### Guidelines
* Use the `Asset Name Prefix` setting to make sure that the paths within the asset bundle are the same as they would be in GameData. Textures are cached and loaded by their path only, so if your paths are unique then the wrong texture might be loaded.

  If your textures are in the unity project in `Assets/Textures` but they would normally be in GameData under `MyPlanetPack/PluginData` then you should set `Input Path` to `Assets/Textures`, `Asset Name Prefix` to `MyPlanetPack/PluginData`, and then you can access them using the path `MyPlanetPack/PluginData/<path the Textures folder>`.