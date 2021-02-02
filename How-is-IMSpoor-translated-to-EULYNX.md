This page explains the process of translating IMSpoor XML into EULYNX data.

## EULYNX path traversal
The entry point to the app is "IMSpoorToEulynxTranslateService" which instantiates a Eulynx class. The Eulynx classes are C# partial classes. I used the Microsoft program xsd.exe to convert the Eulynx XSDs into partial classes, each of which is stored in a separate file. The C# keyword `partial` indicates that one single class can be stored in separate files. 

This allows 
1. separating generated and hand-written code.
2. storing methods and properties separately from each other. 
3. looser coupling of XSD-input from proprietary code so that both can evolve more easily at their own pace.
4. enriching external data models without infringing copyright.

## Acquiring IMSpoor equivalents
The translate service mentioned above makes a new Eulynx class by calling a basic constructor, containing only its direct child properties. These properties are supplied, before the constructor is called, by the `ReadIMSpoorFileService`. This class reads IMSpoor XML data, parses it, and reflects it onto C# IMSpoor models, that were previously generated from XSD files.

### ReadIMSpoorFileService
The `ReadIMSpoorFileService` delivers data using XML-to-LINQ. XML data has been loaded into the instance and parsed into "XElement" classes, and can then be queried by LINQ. Now C# can use the data structure.

### Extra sources
[StackOverflow question on loading XSDs into c# classes](https://stackoverflow.com/questions/64332423/xsd-exe-multiple-classes-with-same-name-separation)
