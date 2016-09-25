## FdfCommonServices API
The Service layer is the icing on the onion (I started the layers of the onion, not cake, earlier, so it best to stay consistent). The [FdfCommonServices](../blob/master/src/main/java/com/fdflib/service/impl/FdfCommonServices.java) abstract class contains the implementation for many common service methods.  You can extend this class in your application and partake in all the available 4DF API goodness.

## Example Service
Here is an example User service that extends FdfCommonServices and overloads some methods and adds a few of it's own.



