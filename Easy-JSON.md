# Easy JSON management
It's a easy way to -write, -replace(only for values) and -delete JSON files / This feature is slower than manually manage the json system.

### It's important to check that the keys and values ​​are assigned correctly.

!An important point is that all the key routing is splitted by dots! <p>
"sound.id.namespace" <p>
"position.x"<p>
"season.summer"

### Write 

You can create a json file just asigning a list of String values for key names, and a variable list for its value (String, Int, Boolean, Object).
It doesn't replace the file by default.

```
EasyJSON.write("config", "world_season",
    List.of(
        "time", "season","snowy", "rainy"
    ),
    List.of(
        "early", "spring", false, true
    ));
```
```
{
  "time" : "early",
  "season" : "spring",
  "snowy" : false,
  "rainy" : true
}
```
Also this has an enumerator to change write method behavior
```
UPDATE,
ADD,
REPLACE,
ADD_AND_UPDATE,
NOTHING
```
```
EasyJSON.write("config", "world_season",
    List.of(
        "time", "season","snowy", "rainy"
    ),
    List.of(
        "early", "spring", false, true
    ), UpdateMode.UPDATE); ///This is how write will behave 
```
### Write and Encrypt

There is a low level encrypter, just change "write" to "write_encrypt" and add a String as the key or password for the file, compatible with the past write methods
```
EasyJSON.write_encrypt("config", "world_season",
    List.of(
        "time", "season","snowy", "rainy"
    ),
    List.of(
        "early", "spring", false, true
    ), UpdateMode.UPDATE, "encrypt_key");
```

This is also compatible with read and replace methods, just put the same key you used to encrypt it.

### Read
There are some by default values types, but also can get a Object.

![image](https://github.com/user-attachments/assets/82e9a457-29b4-4bd5-ad18-0a93292d7b2d)

Only select an specific key of the json file and use its type of value to select the correct read method
```
BP.LOG.info(
    EasyJSON.readString("config", "world_season", "season")
);
```

![image](https://github.com/user-attachments/assets/6e8a7acf-7e68-442b-8fa9-8c34fc2ffcaa)

### Replace 
There is only one replace that use Objects(String, int, boolea, ...)
```
//Single value types

EasyJSON.replace("config", "world_season",
    List.of(
        "season"
    ),
    List.of(
        "summer")
    );

//Multiple value types

EasyJSON.replace("config", "world_season",
    List.of(
        "time", "rainy"
    ),
    List.of(
        "mid", false)
);
```


## Object nesting
Lists must be writen into a simple write method, for the time it can't be writen without it.

Also they are a list of String-key and Object-value.

in this case "feature" is asigned to the .nestObject, and it containing both lists.


In the basics "```EasyJSON.nestObject(List.of("ice", "temperature"),List.of(false, Temperature.HOT))```" is taken as a entire Object, same for lists


**It supports custom Enums and need to be readed as Objects**

```
EasyJSON.write("config", "world_season",
    List.of(
        "time", "season","snowy", "rainy", "feature"
    ),
    List.of(
        "early", "spring", false, true, EasyJSON.nestObject(
            List.of("ice", "temperature"),
            List.of(false, Temperature.HOT)) //Temperature as Enum example
    )
);
```

## Listed values

It just creates a listof objects, in this case its asigned to "summer_flowers"
```
EasyJSON.write("config", "world_season",
    List.of(
        "time", "season","snowy", "rainy", "features", "summer_flowers"
    ),
    List.of(
        "early", "spring", false, true,
        EasyJSON.nestObject(
            List.of("ice", "temperature"),
            List.of(false, Temperature.HOT)), //Temperature as Enum example
        EasyJSON.writeList(
            List.of("blazing_sunflower","solar_dahlia", "fiery_lotus"))
    )
);
```

![image](https://github.com/user-attachments/assets/dc573de1-f523-4a74-a601-5245cad66aaf)

## Replace nested and listed Objects
it needs to be called separately, and giving path and file name, 
```
EasyJSON.replace("config","world_season", "features.temperature", Temperature.WARM);
```
![image](https://github.com/user-attachments/assets/c7312673-8c2e-4978-89c6-004df600e229)

This reads all the content of the list
```
EasyJSON.readList("config", "world_season", "summer_flowers");
```

## Delete

It isn't hard to realize what it actualy does, just delete a file.

**Make you sure, another process don't use the file or it may give error**
```
EasyJSON.delete("config", "world_seasons");
```

Any upgrade, request for addition




