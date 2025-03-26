# This is a fast and easy way of create text file content - ¡in-dev!


### Write text file
```
String fileName = "world_season";
String textToWrite = "world_season";
boolean append = false;

TextFile.writer(fileName,textToWrite, append); //"config/" folder by default
```

### Write text file with path
```
String path = "world_season";
String fileName = "world_season";
String textToWrite = "world_season";
boolean append = false;

TextFile.writer(path, fileName,textToWrite, append);
```

### Read text file
```
String fileName = "world_season";
        
Baspig_utils.LOGGER.info(
        TextFile.read(fileName)//"config/" folder by default
);
```

### Read text file with path
```
String path = "world_season";
String fileName = "world_season";

Baspig_utils.LOGGER.info(
        TextFile.read(path, fileName)
);
```

### Delete
```
String fileName = "world_season";
TextFile.delete(fileName);
);
```

### Delete with Path
```
String path = "world_season";
String fileName = "world_season";
TextFile.delete(path, fileName);
);
```