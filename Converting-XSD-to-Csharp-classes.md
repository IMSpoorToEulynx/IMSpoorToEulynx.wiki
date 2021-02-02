This wiki describes how to convert these XSD schemes to C# classes manually. We have tried to use several tools to do this, including XSD.exe and XSD2code, but these are lacking in functionality. To get more specific, the tool needs to add namespaces in front of generated class names, because several classes have conflicting names across different namespaces. This is the reason why we have decided on writing a specification of how the conversion should act.

To manipulate EULYNX XML data using C#, several prerequisites have to be met.
1. The XML's XSD schemes have to be transformed into C# models.
2. The XML data has to be parsed into the transformed C# models.

These C# models should also be able to serialize themselves back into the original XML format.

# Contents

- [1. Namespace](#1-namespace)
- [2. Class](#2-class)
- [3. Attributen](#3-attributen)
  * [3.1. Standaard attributen](#31-standaard-attributen)
  * [3.2 Type attribuut](#32-type-attribuut)
  * [3.3 Root attribuut](#33-root-attribuut)
  * [3.4 Afgeleide elementen](#34-afgeleide-elementen)
- [4. Documentation](#4-documentation)
- [5. Extensions](#5-extensions)
- [6. Fields](#6-fields)
  * [6.1. Conventies](#61-conventies)
  * [6.2. Region tags (Optioneel)](#62-region-tags)
- [7. Properties](#7-properties)
  * [7.1. Elements (Optioneel)](#71-elements)
  * [7.2. Documentation](#72-documentation)
  * [7.3. Lazy loading (Optioneel)](#73-lazy-loading)
- [8. List items](#8-list-items)
  * [8.1. Expected behaviour](#81-expected-behaviour)
- [9. Dependencies](#9-dependencies)
  * [9.1. Default](#91-default)
- [10 Don'ts](#10-don-ts)

# Disclaimer: Current situation
Although the tutorial below can still be applied to use with the application, we chose to move away from XSD to C# generation. Instead, we convert UML to C# classes by the use of XSLT. Read more about this on this page: [Converting UML to C# classes](Converting-UML-to-Csharp-classes).

# 1. Namespace
Namespaces of classes must conform to the following format:
“Models.TopoModels.Eulynx.schema”
Where 'schema' is shown, fill in the name of the XSD schema. 

Several examples:

```c#
namespace Models.TopoModels.Eulynx.EULYNX_XSD {}
namespace Models.TopoModels.Eulynx.Common {}
namespace Models.TopoModels.Eulynx.ProRail {}
```

# 2. Class
The tool should generate the classes as a public partial.

An example:

```c#
public partial class Version
{

}
```


# 3. Attributes
## 3.1.	Default attributes
The fields below are generated in the same way for each element.

```c#
[System.CodeDom.Compiler.GeneratedCodeAttribute("xsd", "4.8.3928.0")]
[System.SerializableAttribute()]
[System.ComponentModel.DesignerCategoryAttribute("code")]
```

There's an exception for **Enums**, which should contain the 'DesignerCategoryAttribute' attribute.

## 3.2 Type attribute
Each element has an XmlTypeAttribute. This attribute gives you control over the schemas within your XML. Adjust the parameter Namespace to which XSD namespace is applicable.

```c#
[System.Xml.Serialization.XmlTypeAttribute(Namespace="http://www.railtopomodel.org/schemas/Common")]
```

## 3.3 Root attribute
The XmlRootAttribute attribute describes what the root of that element will look like in the XML. An element name is given, which identifies the element. XmlRootAttribute attributes are unique, and multiple classes cannot use the same XmlRootAttribute attribute.

```c#
[System.Xml.Serialization.XmlRootAttribute("associatedNetElement", Namespace="http://www.railtopomodel.org/schemas/Common", IsNullable=false)]
```

The IsNullable parameter will always be false.

## 3.4 Derived elements
All derived elements must be declared in c# to the parent. This is done using XmlIncludeAttribute. 

An example:

AssociatedNetElementIntrinsic derives from AssociatedNetElement. This must be indicated at AssociatedNetElement. An attribute is added to the AssociatedNetElement class:

```c#
[System.Xml.Serialization.XmlIncludeAttribute(typeof(AssociatedNetElementIntrinsic))]
```

Of course, multiple XmlIncludeAttribute attributes can occur with one class. Sometimes this is a list of dozens of XmlIncludeAttribute attributes.

# 4. Documentation
Documentation can be put in front of the class using c# comments. 

An example:

```c#
/// <summary>
/// root element of an EULYNX XML. This is an instance of the XSD produced by EULYNX DP.
/// </summary>
```

These comments have to be generated above the attributes.

# 5. Extensions
Extensions must be defined when defining the class. 

An example:

```c#
public partial class ControlRelation : EULYNX_Signalling.ConfiguredBaseObject {
```

Here the class ControlRelation is defined. This class is an extension to the ConfiguredBaseObject class.
It is very important to add the namespace to each extension, as has been done above. This will prevent complications of classes over multiple namespaces that have the same name.

# 6. Fields
## 6.1. Conventies
Fields are always written in lowerCamelCase, with an underscore as prefix "_". If the underscore is forgotten, a conflict can occur in relation to the property.

Fields are always private.

A field's type must always be preceded by a namespace. 

An example: 

```c#
private Signalling.Signal[] _ownsSignal;
```


## 6.2. Region tags
Fields should be surrounded with the following region tags:

```c#
#region Private fields
#endregion
```

An example:

```c#
#region Private fields
private EULYNX_XSD.Version _isReleaseVersion;
private EULYNX_XSD.RtmEntities _ownsRtmEntities;
private EULYNX_XSD.SignallingEntities _ownsSignallingEntities;
#endregion
```

# 7. Properties
## 7.1. Elements
Elements must have the following attribute:

```c#
System.Xml.Serialization.XmlElementAttribute("elementName", Order=0)]
```

ElementName must be filled with the name of the particular element. The 'Order' parameter must be an incrementing integer, which reflects the order of the properties in the element. Element name and order may be dropped if it is not available. 

## 7.2. Documentation
Properties can also be documented. These can be inserted using comments directly above each property. 

An example:

```c#
/// <summary>
/// This is an explaination of a property
/// </summary>
```

## 7.3. Lazy loading
Properties need to implement lazy loading. This is quite simple and can be done within the property with get; and set; keywords. 

An example:

```c#
public EULYNX_XSD.Version isReleaseVersion
{
  get; set;
} ``` 

# 8. List items
## 8.1. Expected behavior
For list items, arrays are used. 

An example:

```c#
private EULYNX_XSD.XsdGeneratorVersion[] _generatedByTool;
public EULYNX_XSD.XsdGeneratorVersion[] generatedByTool{ }
```


# 9. Dependencies
## 9.1. Default
There are some standard dependencies, which must be generated at the top of each class. 

It concerns:

```c#
using System;
using System.Diagnostics;
using System.Xml.Serialization;
using System.Xml;
```

When the namespace is correct, no other dependencies are needed. These are automatically used to define the namespace for a class.

# 10 Don'ts
There are some things that need to be mentioned so that they can't fail in the future.

* Do not generate the c# attribute `[System.Diagnostics.DebuggerStepThrough]`. This attribute will cause debuggers to skip functions on classes, and this is even true for all partial classes of that class.
* Do not generate classes with integrity behind them. Avoid the following situation at all times: `public partial class Signal1 : Signal`. This problem can occur when a class from a namespace has to send a class from another namespace with the same name. (#5-Extensions)

# Expected output
When all steps above have been performed, it should look like this.
![](http://jurjenverbruggen.nl/drops/prorail/images/csharpeindresultaat.jpg)
![](http://jurjenverbruggen.nl/drops/prorail/images/csharpeindresultaat2.jpg)

# Sources
* Microsoft (z.d.). .NET API browser. Microsoft Docs. Retrieved January 11, 2021, from https://docs.microsoft.com/en-us/dotnet/api/
* Experiences of Mr. Jurjen Verbruggen