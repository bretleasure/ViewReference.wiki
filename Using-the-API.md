## Using the API

The `GetViewReferenceAddin()` extension method for `Inventor.Aplication` can be used to get the instance of `ViewReferenceAutomation`.

`ViewReferenceAutomation` includes the following methods that can be used:

| Method Name                                                  | Description                                                      |
|--------------------------------------------------------------|------------------------------------------------------------------|
| CreateReferences(`ViewReferenceSettings`)                    | Adds references to all drawing views using the default settings  |
| CreateReferences(`DrawingDocument`, `ViewReferenceSettings`) | Adds references to all drawing views using the provided settings |
| CreateReferences(`DrawingView`)                              | Adds references to the one view using the default settings       |
| CreateReferences(`DrawingView`, `ViewReferenceSettings`)     | Adds references to the one view using the provided settings      |
| RemoveReferences(`DrawingDocument`)                          | Removes references from all drawing views                        |
| RemoveReferences(`DrawingView`)                              | Removes references from the one view                             |

### Extension Methods

Extension methods on the `DrawingDocument` and `DrawingView` types can also be used. Using these extension methods does not require getting an instance of `ViewReferenceAutomation`.

#### `DrawingDocument`

| Method Name | Description                                                                  |
| - |------------------------------------------------------------------------------|
| AddViewReferences() | Adds references to all views in the drawing document using default settings  |
| AddViewReferences(`ViewReferenceSettings`) | Adds references to all views in the drawing document using provided settings |
| RemoveViewReferences() | Removes references from all views in the drawing document |

#### `DrawingView`

| Method Name | Description                                             |
| - |---------------------------------------------------------|
| AddViewReference() | Adds references to drawing view using default settings  |
| AddViewReference(`ViewReferenceSettings`) | Adds references to drawing view using provided settings |
| RemoveViewReference() | Removes references from drawing view                    |

### C# Example
```csharp
var dwgDoc = (DrawingDocument)inventorApp.Documents.Open(@"C:\Work\MyDrawing.idw");

//Using ViewReferenceAutomation method

var viewRefAddin = inventorApp.GetViewReferenceAddin();

viewRefAddin.CreateReferences(dwgDoc);

//or using Extension method

dwgDoc.AddViewReferences();
```

### iLogic Example
```vb
AddReference "ViewReference"
Imports ViewReference

Dim dwgDoc As DrawingDocument
dwgDoc = ThisDoc.Document

'Using ViewReferenceAutomation method

Dim viewRefAddin As ViewReferenceAutomation
viewRefAddin = ThisApplication.GetViewReferenceAddin()

viewRefAddin.CreateReferences(dwgDoc)

'or using Extension method

dwgDoc.AddViewRerences()
```
