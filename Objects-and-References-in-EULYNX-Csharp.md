EULYNX XML data that is parsed into C# classes are hard to work with, especially if you're working with references to objects. References in XML work differently than they do in C#.

XML objects are referenced to one another using unique IDs. Instead of pointing to a location in memory as C# does, references point to an assigned unique ID. We want to leave this structure of XML data intact, since the transformed data may be serialized back to XML at one point.

These references to IDs aren't simply strings but are implemented using the `tElementWithIDref` object. The ID is then retrievable with its `@ref` property. A reference always points to a EULYNX `BaseObject`, which has a match UUID property. To get the instance of this object, several functions have been added to the tElementWithIDref class.

Mapping:
`tElementWithIDref.@ref` = `baseObject.uuid`

## Contents
- [Object structure](#Object-structure) Explanation of BaseObject
- [Object to a reference](#Object-to-a-reference) Converting an object to a reference
- [Reference to an object](#Reference-to-an-object) Converting a reference to an object

## Object structure
All objects within EULYNX derive from the class `BaseObject`. This class contains only a UUID, to identify the inheriting instance with. 

## Object to a reference
To get a handle of the object using a reference, a few methods have been added that do the searching for you. `tElementWithIDref` has been extended with a static function `GetTElementsWithIDref(BaseObject[])`([alternations](#alternations)), which exactly does this job for us.  

Usage: `tElementWithIDref.GetTElementsWithIDref(BaseObject[])`

### Alternations
* `tElementWithIDref GetTElementWithIDref(BaseObject)`
* `tElementWithIDref[] GetTElementsWithIDref(BaseObject)`
* `tElementWithIDref[] GetTElementsWithIDref(BaseObject[])`

## Reference to an object
Converting a reference to an object is a bit harder, but is also supported. The class `BaseObject` has been extended with a static function:<br/>
`T[] Find\<T\>(T[] allElements, tElementWithIDref needle) where T : BaseObject`<br/>
`T[] Find\<T\>(T[] allElements, tElementWithIDref[] needles) where T : BaseObject`<br/>

Usage: `BaseObject.Find(allBaseObjects[], refNeedle)`

As seen above, this function does need to be supplied with a list of objects, to search for the reference. The function returns all found elements that match the needle(s).
