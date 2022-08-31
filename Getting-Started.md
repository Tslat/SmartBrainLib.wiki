To get SBL working in your dev environment, you'll need to do the following:

NOTE: For the time being I'm just using the raw jars for dependencies. I'll move to a combined jar & maven in time

1. Download both the SmartBrainLib jar, and the SmartBrainLib sources jar
![image](https://user-images.githubusercontent.com/7098525/187795687-da7374b0-e3ef-4435-9b8f-2115dd29c080.png)

2. Create a libs folder in the root directory of your project
![image](https://user-images.githubusercontent.com/7098525/187795872-a2a95ca6-4830-4d06-b00b-20ffe019d2a1.png)

2. Add a *libs* repo to your build.gradle repositories block
* 