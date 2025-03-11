# This is a fast and easy way of create text file content - ¡in-dev!

### Create text file
```
String fileName = "world_season";

TextFile.create(fileName); //"config/" folder by default
```

### Create text file with path
```
String path = "config/baspig_utils";
String fileName = "world_season";

TextFile.create(path, fileName);
```


### Create text file with path
```
String fileName = "world_season";
String textToWrite = "world_season";
boolean append = false;

TextFile.writer(fileName,textToWrite, append); //"config/" folder by default
```

### Create text file with path
```
String path = "world_season";
String fileName = "world_season";
String textToWrite = "world_season";
boolean append = false;

TextFile.writer(path, fileName,textToWrite, append);
```

### Create text file with path
```
String fileName = "world_season";
        
Baspig_utils.LOGGER.info(
        TextFile.read(fileName)//"config/" folder by default
);
```

### Create text file with path
```
String path = "world_season";
String fileName = "world_season";

Baspig_utils.LOGGER.info(
        TextFile.read(path, fileName)
);
```