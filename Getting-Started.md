To get SBL working in your dev environment, you'll need to do the following:

NOTE: For the time being I'm just using the raw jars for dependencies. I'll move to a combined jar & maven in time

1. Download both the SmartBrainLib jar, and the SmartBrainLib sources jar

![image](https://user-images.githubusercontent.com/7098525/187795687-da7374b0-e3ef-4435-9b8f-2115dd29c080.png)


2. Create a libs folder in the root directory of your project

![image](https://user-images.githubusercontent.com/7098525/187795872-a2a95ca6-4830-4d06-b00b-20ffe019d2a1.png)


3. Add a *libs* repo to your build.gradle repositories block

```groovy
repositories {
    flatDir {
        dir 'libs'
    }
}
```


4. Add both the SBL jar and the SBL sources jar to your build.gradle dependencies block. The main jar should be `implementation`, and sources should be `compileOnly`

```groovy
dependencies {
    implementation fg.deobf("libs:SmartBrainLib-Forge-1.1")
    compileOnly fg.deobf("libs:SmartBrainLib-Forge-1.1-sources")
}
```

5. Refresh gradle in your IDE

![image](https://www.jetbrains.com/idea/guide/static/40efdab3c82d9d9e97917c3a1b0a44d4/c2d13/load-gradle-changes.png)


6. Regen runs in your IDE

![unknown](https://user-images.githubusercontent.com/7098525/187797330-58e31375-65c1-471f-8aab-ae2f22826caa.png)

7. Add the dependency to your mods.toml

```
[[dependencies.mymodid]]
    modId="smartbrainlib"
    mandatory=true
    versionRange="[1.1,)"
    ordering="NONE"
    side="SERVER"
```

You should now be able to use SBL in your dev and compile your mod with it as a dependency!