KSPTextureLoader supports a number of different file formats. This page serves to document them along with my recommendations for which ones you should use for a given use case.

This page does not cover how to convert your source textures into dds textures. For that, see the [dds format guide](https://kopernicuswiki.org/Guides/DDSFormatGuide/) by ballisticfox.

## Recommended Texture Formats
### Kopernicus
As a general rule of thumb all textures that are meant to be used by PQS should stay loose on disk. If you do this then Kopernicus can memory-map them, and that means they take up almost no memory for users. Other textures can be left as files on disk or put in asset bundles as you desire.

#### PQS Heightmaps
Use R8 or R16 dds textures. If you don't mind the compression artifacts you can even use BC4 textures. If possible, I recommend authoring your heightmaps with 16-bits worth of precision and then converting them to a final dds file, that way if you encounter terracing when using R8 then you can convert your source texture to R16 to fix it.

#### PQS Colormaps
Use a BC7 dds texture. If you intend to also use the colourmap in a shader (scaled space, parallax, etc.) then you can also use DXT5 or DXT1 if you want better MacOS support.

#### Biome Maps
Either a png or the kopernicus palette formats in a dds texture. These are never read from the GPU, so do not put them in an asset bundle. See the palette map section below for an easy way to generate a palette dds texture from a source image.

I don't particularly recommend using an R8 texture for your biome colors since it will make the biomes unreadable from the cheat menu or SCANsat.

### Shader Colourmaps
Use BC7 if you aren't worried about MacOS support, otherwise use DXT5 if you use the alpha channel, and DXT1 otherwise. These can be packed into an asset bundle if you so choose.

This category includes any texture used for a scaled space object in Kopernicus (rings, planets, etc) and any texture used by parallax continued.

### Shader Normal Maps
If the shader supports it then use BC5, otherwise use DXT5nm. All KSP builtin shaders and most 3rd party shaders expect DXT5nm. These can be packed into an asset bundle if you so choose.

### Shader Heightmaps
Use BC4. It saves the most memory and the heightmaps used for parallax do not need much precision. If you don't want to ship another texture you can reuse your planet's heightmap texture here, just make sure that it has mipmaps when you do so.

## Supported Texture Formats
### DDS
KSPTextureLoader can load a DDS texture that has any of the following formats:
* R8
* R16
* Alpha8
* RGB24
* RGBA32
* DXT1
* DXT5
* BC4
* BC5
* BC6H
* BC7
* RG16
* ARGB4444
* RGBA4444
* RGB565
* BGRA32
* ARGB32
* RHalf
* RGHalf
* RGBAHalf
* RFloat
* RGFloat
* RGBAFloat
* RGB9e5Float
* RG32
* RGB48
* RGBA64

If you pack them into an asset bundle then it can also load DXT1Crunched and DXT5Crunched textures, though they cannot be used as readable texture nor can they be loaded as CPU textures (e.g. for PQS).

### Kopernicus Palette Textures
These are either a 16-color or 256-color palette map that is then stashed into a dds texture. These are fully supported by KSPTextureLoader.

You can convert an existing texture (dds or png) into a palette map using `ksp-texture-util`:
```bash
ksp-texture-util palette <input texture> --output output.dds
```

The command will print out the palette colors. It will also attempt to adjust the colors slightly so that the biome map can be compressed to RGB565 at runtime and emit a warning if unable to do that. This is so that the biome map takes up less GPU memory when loaded by parallax continued.

### PNG Textures
KSPTextureLoader supports png images. All png images get decompressed to RGBA32 by unity when loaded. They are useful for development but I don't recommend shipping them for anything other than biome maps.

### JPG Textures
KSPTextureLoader supports jpg images. All jpg images get decompressed to RGBA32 by unity when loaded. They are useful for development but should be converted to BC7/DXT5/DXT1 for the final released version.