So you want to use asset bundles for your planet assets? This page will show you how.

## Prerequisites
Before getting started you will need
* The appropriate `ksp-texture-util` executable from [the release page](https://github.com/KSPTextureLoader/releases/latest)
* Your textures. Ideally you will want these to be in the release format (i.e. DDS files). See the kopernicus [dds format guide](https://kopernicuswiki.org/Guides/DDSFormatGuide/) for instructions on how to convert textures to compressed dds files.

## Building an Asset Bundle
To start, you should put all your textures in a directory as if they were installed in `GameData`. The paths you use here will control how you refer to these textures in your configs. Let's assume we have our very own planet pack with these textures:
```
Textures/
├── Maximus_Color.dds
├── Maximus_Height.dds
└── Maximus_Normal.dds
```

To build this into an asset bundle you can then open a terminal in the same directory as the `Textures` folder and run this command
```bash
ksp-texture-util bundle Maximus -o maximus.unity3d --prefix Maximus/PluginData
```

This will create an asset bundle that has 3 textures:
- `Maximus/PluginData/Maximus_Color.dds`
- `Maximus/PluginData/Maximus_Height.dds`
- `Maximus/PluginData/Maximus_Normal.dds`

> [!NOTE]
> `ksp-texture-util` builds the bundle paths by doing `<prefix path>/<path relative to input dir>`. You can use this to build the
> path you want it to be in relative to GameData without needing to literally create that folder structure.

Unfortunately, the asset bundle we generate for this isn't quite correct. By default, `ksp-texture-util` makes all textures sRGB. The problem is that height and normal maps are linear textures, and making them sRGB won't really be right. Unity ignores sRGB vs not for compressed textures, but we should get this right in any case. To fix this we'll need a properties file.

That looks something like this:
```yaml
# properties.yaml
properties:
  - files: '*_Normal.dds'
    colorSpace: linear # make all normal maps linear
  - files: '*_Height.dds'
    colorSpace: linear # make all heightmaps linear
```

The properties file is a YAML file. The way it works is that you use `files: ...` to select a bunch of files using a glob (for example, `**/*_Height.dds`) and then you can set properties of the selected textures. Later entries will override earlier ones, so you can set defaults and then override them later.

> [!NOTE]
> There are quite a few different properties you can set on a texture. See the
> [readme](https://github.com/Phantomical/KSPTextureLoader/tree/main/src/KSPTextureUtils) for a complete list.

We can now rebuild our asset bundle using the properties file.
```bash
ksp-texture-util bundle Maximus -o maximus.unity3d --prefix Maximus/PluginData --properties properties.yaml
```

So now we have built the bundle. How do we check that we did everything right? Luckily, `ksp-texture-util` has an `extract` command we can use. First make a `GameData` directory, then
```bash
ksp-texture-util extract maximus.unity3d -o GameData
```

With any luck you'll see this inside GameData
```
Maximus
└── PluginData
   ├── Maximus_Color.dds
   ├── Maximus_Height.dds
   └── Maximus_Normal.dds
```

And that's it! To use your new asset bundle in game all you need to do is add the appropriate config so KSPTextureLoader knows about it:
```
@KSPTextureLoader
{
    AssetBundle
    {
        # For any textures whose paths are under Maximus/
        prefix = Maximus
        # ... KSPTL will also look in this bundle
        bundle = Maximus/maximus.unity3d
    }
}
```

For more details you can also check out the [Shipping Textures Using Asset Bundles](./Shipping-Textures-Using-Asset-Bundles) page.

