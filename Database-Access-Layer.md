## Choosing your Database
4DFLib currently support using 
* HyperSQL (configured by default)
* MySQL
* PostgreSQL

In order to set which database you want the library to use and tell it how and were to connect you can instatiate the [FdfSettings](../blob/master/src/main/java/com/fdflib/util/FdfSettings.java) singleton where before you initialize the libary:

````
// get the 4dflib settings singleton
FdfSettings fdfSettings = FdfSettings.getInstance();
````

See [FdfSettings](../blob/master/src/main/java/com/fdflib/util/FdfSettings.java) for more details on how to configure your specific database or the [Getting Started](wiki/Getting-Started) section of the wiki.

## Implementing a custom database connection

If you wish to use a datastore besides HyperSQL, MySQL or PostgreSQL, see the following [package](../tree/master/src/main/java/com/fdflib/persistence) for detail on how to implement it.



## Queries