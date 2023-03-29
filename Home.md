This is a library mod for the [Fabric](https://fabricmc.net/) API, based around [Minecraft](https://minecraft.net).

This project has 3 major concepts:

 - [Attributes](Attributes)
 - [Item Inventory Management](Item-Inv-Management)
 - [Fluid Inventory Management](Fluid-Inv-Management)

# Usage

Currently you can use this by adding this to your build.gradle:

```gradle
repositories {
    maven {
        name = "AlexIIL"
        url = "https://maven.alexiil.uk/"
    }
}

dependencies {
    modCompile "alexiil.mc.lib:libblockattributes-all:0.11.0"
}
```

