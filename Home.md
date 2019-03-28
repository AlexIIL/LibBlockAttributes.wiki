This is a library mod for the [Fabric](https://fabricmc.net/) API, based around [Minecraft](https://minecraft.net).

This project has 3 major concepts:

 - [Attributes](Attributes)
 - [Item Inventory Management](Fluid Inv Management)
 - [Fluid Inventory Management](Item Inv Management)

# Usage

Currently you can use this by adding this to your build.gradle:

```
repositories {
    maven {
        name = "BuildCraft"
        url = "https://mod-buildcraft.com/maven"
    }
}

dependencies {
    modCompile "alexiil.mc.lib:libblockattributes:0.3.0"
}
```

