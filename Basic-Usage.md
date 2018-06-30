In order to save data, all objects to be saved need to have ONE of the following implemented:
* Implement DataSerializable


# Saving

All game objects that need to be saved/loaded should 
'
# Implementing DataSerializable

Where possible, objects should be serialised through the `DataSeializable` interface.

``` java
public class MyObject implements DataSerializable {
  
  // Some primitive data
  final int a, b;
  // Some object data (make sure all saved objects can be serialised)
  final MyObject somethingElse;

  // Constructor used to restore this object from the save file
  // Note:
  // * Used the @constructor annotation. This is not needed, but makes the purpose 
  //     clearer and stops IDE warnings about an unused constructor
  // * Visibility is private. Any level can be used. For classes which extend others, 
  //     make sure to call the parent constructor. Therefore, if your class is intended
  //     to be extended, it is recommended to set the visibility to protected
  @constructor
  private MyObject(DataIn data) {
    // See 'Data Type Compatibility' page for more info on reading data
    a = data.readInt("a");
    b = data.readInt("b");
    somethingElse = data.read(MyObject.class, "something");
  }
  
  // The constructor used in normal Java code. 
  public MyObject(int a, int b, MyObject thing) {
    this.a = a;
    this.b = b;
    this.somethingElse = thing;
  }

  // The method used to save the data. 
  @override
  void bundleInto(DataOut data) {
    // data is an empty bundle, thus, there will be no name conflicts
    data.put("a", a);
    data.put("b", b);
    // somethingElse will be stored in a separate bundle.
    // NEVER MANUALLY CALL THE bundleInto METHOD TO SAVE OBJECTS
    data.put("something", somethingElse);
  }

}
```


## Writing data
The DataSerializable interface has only one method: `bundleInto`. It is through this method that the object is saved.

The `bundleInto` method has a `DataOut` parameter passed to it. 


The passed `DataOut` object is unique to the saved instance and so there is no need to worry about name clashes.

## Restoring data
