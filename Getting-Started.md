To get SBL working in your dev environment, you'll need to do the following:

1. Add the library to your dependencies

Example usage:
```groovy
repositories {
    exclusiveContent {
        forRepository {
            maven {
                name = 'SmartBrainLib'
                url = 'https://dl.cloudsmith.io/public/tslat/sbl/maven/'
            }
        }
        filter { 
            includeGroup('net.tslat.smartbrainlib')
        }
    }
}
```

### NeoForge:
```groovy
dependencies {
    implementation "net.tslat.smartbrainlib:SmartBrainLib-neoforge-${project.minecraft_version}:${project.sbl_version}"
    // Example: implementation "net.tslat.smartbrainlib:SmartBrainLib-neoforge-1.21.1:1.16.5"
}
```

### Forge:
```groovy
dependencies {
    implementation fg.deobf("net.tslat.smartbrainlib:SmartBrainLib-forge-${project.minecraft_version}:${project.sbl_version}")
    // Example: implementation fg.deobf("net.tslat.smartbrainlib:SmartBrainLib-forge-1.21.1:1.16.5")
}
```

### Fabric:
```groovy
dependencies {
    modImplementation "net.tslat.smartbrainlib:SmartBrainLib-fabric-${project.minecraft_version}:${project.sbl_version}"
    // Example: modImplementation "net.tslat.smartbrainlib:SmartBrainLib-fabric-1.21.1:1.16.5"
}
```

2. Refresh gradle in your IDE

![image](https://www.jetbrains.com/idea/guide/static/40efdab3c82d9d9e97917c3a1b0a44d4/c2d13/load-gradle-changes.png)


3. (If on Forge) Regen runs in your IDE

![unknown](https://user-images.githubusercontent.com/7098525/187797330-58e31375-65c1-471f-8aab-ae2f22826caa.png)

4. Add the dependency to your mods.toml

```
[[dependencies.mymodid]]
    modId="smartbrainlib"
    mandatory=true
    versionRange="[1.16,)"
    ordering="NONE"
    side="SERVER"
```

You should now be able to use SBL in your dev and compile your mod with it as a dependency!