⚠⚠ DISCLAIMER!! THIS IS AN ADAPTATION OF LUDOCRYPT'S LIMLIB WIKI FOR THIS FABRIC PORT OF THE LIBRARY ⚠⚠

Welcome to the LimLib wiki! Here you can find all the information about Limlib and how to use it! First things first, lets get you installed with Limlib in the first place!
### Installation
This Limlib fork is a Fabric library, so it is currently only compatible with said loader.

In your build.gradle, add Jitpack, then limlib.
```gradle
repositories {
    maven {
        url = 'https://jitpack.io'
    }
}

dependencies {
    modImplementation("com.github.northernlimit:Liminal-Library-Fabric:${project.limlib_version}")
    include("com.github.northernlimit:Liminal-Library-Fabric:${project.limlib_version}")
}
```
You must also go into your gradle.properties
```gradle.properties
limlib_version = v-11.31
```