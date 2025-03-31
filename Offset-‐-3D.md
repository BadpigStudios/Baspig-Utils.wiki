## About
It's an 3D class to manage coordinates offset.

It's to basic for now, but it adds random offset between values.

### Instantiate
```
new Offset(10 , 60 , 10);
```
It supports random offset
```
new Offset(10 , 60 , 10, 
        8); // Adds a random offset between 0 and the given value, in this case 8.

new Offset(10 , 60 , 10, 
        8, 16); // Adds a random offset between the first given value (in this case 8) and the last given value, in this case 16.
```

### Basic getter.
```
Offset offset = new Offset(0,0,0); 

offset.getX();
offset.getX(); //By default doubles
offset.getX();

offset.getXInt();
offset.getXInt(); //Converted to int, used by BlockPos
offset.getXInt();
```