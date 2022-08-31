SBL is open to [pull requests](https://github.com/Tslat/SmartBrainLib/pulls) and always looking for contributions of custom behaviours, sensors, and memory types. The more we can build up from the community, the more that will be available to other users.

Note that custom implementations should follow the same style as the existing ones, so take a look at existing similar classes before submitting your PR.

## Code Style
**4-space tabs/indents**
```
public static void method() {
    if (true) {
        // Do thing
    }
}
```

**Line-ending curly braces**
```
public static void method() {

}
```

**Braceless single-line if statements**
```
public static void method() {
    if (myCheckHere())
        return;

    if (myOtherCheck()) {

    }
    else {

    }
}
```

**Early-return negative checks**
```
public static void healIfOnServer(Level level, LivingEntity entity) {
    if (level.isClientSide())
        return;

    entity.heal(entity.getMaxHealth());
}
```

**Use FastUtil collections**
```
List<Entity> entities = new ObjectArrayList();
Int2ObjectOpenHashMap<Entity> entityIdMap = new Int2ObjectOpenHashMap();
```

**Avoid streams**
```
List<LivingEntity> livingEntities = new ObjectArrayList();

for (Entity entity : myEntityList()) {
    if (entity instanceof LivingEntity livingEntity)
        livingEntities.add(livingEntity);
}
```