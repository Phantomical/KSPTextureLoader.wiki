So you want to use asset bundles for your planet assets? This page will show you how.

## Getting Started
Before getting started you will need
* Unity 2019.4.18f1. Make sure to use exactly this version as that was the version KSP was built with. Other versions are not guaranteed to work as expected.
* Your textures. Ideally you will want these to be in the release format (i.e. DDS files) but you can also let unity do the conversion for you.

Install Unity and create a project. If you have an existing one already, then you can use that as well.

## Setting Up The Editor
We will be using <https://github.com/Phantomical/KSPTextureBundler> in order to build the asset bundles. In order to install it you should

* Open the Unity Package Manager in your project (menu: Window > Package Manager)
* Click the + (Add) button at the top-left corner of the window.
* Choose "Add package from git URL..."
* Enter <https://github.com/Phantomical/KSPTextureBundler.git> as the URL.
* Click Add. The package manager will download and install the main branch.

Once installed it will add:
* A new entry in the project settings (KSP Texture Bundler > Asset Bundle Settings)
* A new menu entry (menu: KSP Texture Bundler > Build Asset Bundles)

At this point you can add your assets to the project. Basically, just create a new folder under `Assets` and drop your textures in. If you already have the assets available then you should reimport the folder (left click menu > Reimport).

For the rest of this guide I will be demonstrating using Parallax Continued's planet textures for Kerbin. My folder structure under `Assets` will look like this:
```
Assets/Parallax_StockPlanetTextures
├── Kerbin
│   ├── PluginData
│   │   ├── Kerbin_Atmo.dds
│   │   ├── Kerbin_Color.dds
│   │   ├── Kerbin_Height.dds
│   │   ├── Kerbin_Normal.dds
```

## Configuration
Next up, open up the project settings (menu: Edit > Project Settings) and open the "Asset Bundle Settings" window. You should see something like this:

<img width="876" height="302" alt="image" src="https://github.com/user-attachments/assets/49a73c94-1f85-4edc-8c90-469f6a915ea6" />

You should leave most of the settings here at their defaults. You can change the "Output Path" field to point to where you want your asset bundles to be generated, by default it will stick them in an `AssetBundles` folder in your project directory.

You _can_ manually edit the "Asset Bundle Entries" array in the settings window. However, the UI there is currently pretty terrible. Instead, I suggest you open up the settings asset at `Assets/KSP-Texture-Bundler/Settings.asset`. This contains YAML that you can edit.

> [!NOTE]
> While unity's internal asset format is mostly similar to YAML, there are a few things you can't do. Namely:
> * Add comments (i.e. `# comment`)
> * Add blank lines between entries.
>
> I have found that if you try to do this then Unity will just not parse the later entries.

Here's what my `Settings.asset` looks like after it gets created:
```yaml
%YAML 1.1
%TAG !u! tag:unity3d.com,2011:
--- !u!114 &11400000
MonoBehaviour:
  m_ObjectHideFlags: 0
  m_CorrespondingSourceObject: {fileID: 0}
  m_PrefabInstance: {fileID: 0}
  m_PrefabAsset: {fileID: 0}
  m_GameObject: {fileID: 0}
  m_Enabled: 1
  m_EditorHideFlags: 0
  m_Script: {fileID: 11500000, guid: e486884eb8f3f204283a9f461d5cf287, type: 3}
  m_Name: Settings
  m_EditorClassIdentifier: 
  OutputPath: AssetBundles
  InputPath: Assets
  TemporaryAssetDirectory: Assets/KSP-Texture-Bundler/Temp
  EnableLZ4Compression: 1
  FlipTextures: 1
  CrunchCompression: 0
  Entries: []
```

You should leave most of it alone, we'll be editing the `Entries` field here. Lets add an entry for our Kerbin textures:
```diff
-   Entries: []
+   Entries:
+     - InputPath: Assets/Parallax_StockPlanetTextures/Kerbin
+       OutputName: parallax-stock-planet-textures-kerbin.unity3d
+       AssetNamePrefix: Parallax_StockPlanetTextures/Kerbin
+       Exclude: []
```

There are a couple things to see here:
* **InputPath**: This is the folder your textures are in. All the textures under this folder will be added to the asset bundle.
* **OutputName**: Where to generate the asset bundle under the output path you configured in the settings. You can add folder names and they will get automatically created.
* **AssetNamePrefix**: This is a path that gets added to the start of the asset name in the bundle.

When you build a bundle the assets will be placed at `<asset name prefix>/<path relative to input dir>`.

> [!NOTE]
> This can be a little confusing. Lets look at an example. We'll use the `Kerbin_Height.dds` texture from my assets folder. As a reminder,
> I have my assets organized like this:
> ```
> Assets/Parallax_StockPlanetTextures
> ├── Kerbin
> │   ├── PluginData
> │   │   ├── Kerbin_Atmo.dds
> │   │   ├── Kerbin_Color.dds
> │   │   ├── Kerbin_Height.dds
> │   │   ├── Kerbin_Normal.dds
> ```
>
> Within my project the path to `Kerbin_Height.dds` is `Assets/Parallax_StockPlanetTextures/Kerbin/PluginData/Kerbin_Height.dds`. Our
> input path was `Assets/Parallax_StockPlanetTextures/Kerbin`, so the relative path was `PluginData/Kerbin_Height.dds`. To get the path
> within the asset we then put the `AssetBundlePrefix` at the front, which gives us
> `Parallax_StockPlanetTextures/Kerbin/PluginData/Kerbin_Height.dds`
>
> So to use the `Kerbin_Height.dds` texture you would put `Parallax_StockPlanetTextures/Kerbin/PluginData/Kerbin_Height.dds` in your
> parallax configs.

> [!WARNING]
> There are some footguns to asset bundles. Here's how to avoid them:
> * Always make sure that the path for your textures in the asset bundle is under your mod folder. Textures and asset bundles are loaded
>   based on the full path, so if two mods try to use the same path or directory then you will run into issues.
> * Always add your mod name as a prefix to the asset bundle. If two asset bundles have the same name then unity will fail to load one,
>   even if they are at different locations. Don't name your asset bundle `textures.unity3d`, instead name it
>   `my-planet-mod-textures.unity3d`.
> * If you are converting an existing mod to use asset bundles make sure your texture paths remain the same. That way you don't break
>   anybody that happens to reuse your textures.
>
> If you want to double check that you got things right you can Unity's [Asset Bundle Browser](https://github.com/Unity-Technologies/AssetBundles-Browser) editor extension to look inside the asset bundle.

## Building the Bundle
Now that you have everything configured you can build the asset bundles by going to (menu: KSP Texture Bundler > Build Asset Bundles). This will generate a bundle under the output path you configured in the settings (by default this should be the `AssetBundles` directory in the project folder).

You may also notice some `.manifest` files. These are used internally by unity's build system to track dependencies. You can ignore these, and you don't need to ship them.

At this point you can take a recommendations below, then hop on over to [Shipping Textures Using Asset Bundles](./Shipping-Textures-Using-Asset-Bundles) to see how to actually get them loaded in KSP.

## Import Settings for Mods
Depending on what mod is going to be using your texture you will need to set different import settings on the each texture. This section
documents what you need for each mod.

### Kopernicus
Kopernicus reads textures from the CPU. This means that any textures that are used by Kopernicus **must** have the "Read/Write Enabled" property set to true. In the editor it should look like this

<img width="852" height="233" alt="523516928-0499132d-b3d2-4149-845f-cd0a19b52885" src="https://github.com/user-attachments/assets/0a5a2dc1-7363-4a23-bffc-5a465ad95ed4" />

> [!NOTE]
> Kopernicus (and therefore KSPTextureLoader) supports a custom non-standard palette texture format for DDS textures. Unity does not
> support this and KSPTextureBundler will fail to import it. My recommendation is to keep these as loose files, because there isn't
> really an equally efficient format that is supported in asset bundles.

### Parallax Continued
Parallax only uses textures on the GPU. Some textures may be also loaded by Kopernicus, and those should have the "Read/Write Enabled" option set. Everything else should have "Read/Write Enabled" unset.

If you have non-DDS textures make sure to set the "sRGB" option correctly. Here's how Parallax interprets the textures by default:
* All textures have `isReadable` set to false
* Bump, displacement, influence, wind, and height textures are linear (i.e. have `sRGB` set to false)

This is likely a good starting point for your own config.

Cubemaps should be marked as readable for now. OpenGL on MacOS does not support advanced texture copies, so those textures 

> [!NOTE]
> Unity ignores the `sRGB` setting for DXT1/DXT5/BC7 textures. They will always be interpreted as being linear textures.

## Common Warnings and Errors
* If you are importing L8 or R16 dds textures then you will see this error message in the logs.

  <img width="463" height="57" alt="unsupported-dds-file" src="https://github.com/user-attachments/assets/13c8e724-3f5b-4f95-894b-586b91398c8e" />

  This is harmless. Unity doesn't know how to import these textures but the KSPTextureBundler package takes care of manually importing 
  them.

* DDS textures whose width/height are not multiples of 4 cause internal renderer errors within unity. These should not be placed in asset
  bundles. Use the `Excludes` array on each option in the settings file to exclude them. This lets you specify a filename glob to exclude.

  The exception to this is 1x1 textures, which will automatically be resized to 4x4 textures.

* Unity 2019.4 cannot create asset bundles whose uncompressed size is larger than 4GB. If you are running into errors related to this
  then you need to split up your asset bundles into multiple smaller ones.
