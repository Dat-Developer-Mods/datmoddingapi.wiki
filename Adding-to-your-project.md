DatModdingAPI is available as a maven library at https://maven.datdeveloper.com/

To add to your project, add the following repository in `build.gradle`
```groovy
maven {
    url "https://maven.datdeveloper.com/releases"
}
```

Create a version variable in `gradle.properties`, changing `MINCRAFTVERSION` to your version of minecraft, and `VERSION`
to the latest available version of `Dat Modding API`
```groovy
datmoddingapi_version=MINECRAFTVERSION-VERSION
```

Then add the following dependency in `build.gradle`
```groovy
implementation fg.deobf("com.datdeveloper:datmoddingapi:${datmoddingapi_version}")
```