### **This is a way to create custom points on the world.** <p>
Like putting a sound at an specific point

There is only one type of source, more sources in the future

The folder for each type of source will be created on 
>"run/config/modId/objects/sources"
>
>Example: "run/config/modId/objects/sources/sound"

# Sound Sources

This class creates an sound object at an specific coordinates

Put this into your mod initializer or any method that initiates on start

```
SoundSource.registerAndRun(
    MOD_ID, "cave", "random", ///Mod ID: your mod ID, "cave": the name of your source, "random": a string for the encryption of the source file
    0, 100, 0, /// x,y,z coordinates where the sound will be played

    SoundEvents.AMBIENT_CAVE.value(), ///The sound to play, if the sound is a SoundEvent do not use .value(), if it's a Reference use .value()
    SoundCategory.HOSTILE, ///Category of the sound into minecraft options volume
    100, ///Ticks that the sound will wait for each loop

    Dimension.OVERWORLD ///Dimension where the sound will play
);
```