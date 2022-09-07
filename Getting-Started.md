To get SBL working in your dev environment, you'll need to do the following:

SmartBrainLib doesn't host on a dedicated maven server, so we'll use CurseMaven for dependencies.
To use CurseMaven, follow the instructions they provide:
[https://www.cursemaven.com/](https://www.cursemaven.com/)

1. Add the library to your dependencies

You will want to add both the library jar **and** the sources jar to your project for usability

Example usage:
```groovy
repositories {
    maven {
        url "https://cursemaven.com"
    }
}

dependencies {
    implementation fg.deobf("curse.maven:smartbrainlib-661293:3970841")
    compileOnly fg.deobf("curse.maven:smartbrainlib-661293:3970842")
}
```

2. Refresh gradle in your IDE

![image](https://www.jetbrains.com/idea/guide/static/40efdab3c82d9d9e97917c3a1b0a44d4/c2d13/load-gradle-changes.png)


3. Regen runs in your IDE

![unknown](https://user-images.githubusercontent.com/7098525/187797330-58e31375-65c1-471f-8aab-ae2f22826caa.png)

4. Add the dependency to your mods.toml

```
[[dependencies.mymodid]]
    modId="smartbrainlib"
    mandatory=true
    versionRange="[1.2,)"
    ordering="NONE"
    side="SERVER"
```

You should now be able to use SBL in your dev and compile your mod with it as a dependency!