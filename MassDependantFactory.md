# MassDependantElementFactory
## Concept
MassDependantElementFactory Inherit of Factory
this class manage specificity of creation of [MassDependantElement](https://github.com/Gwennin-G/Mooring-Simulator-gwen/wiki/MassDependantElement).
## Parameters
### Only Readable
* name : String value, detail the name of its type of created elements
* category : String value, detail the category of created elements
* imageFile : String value, detail the image file location of created elements
* length : float value, detail the length of created elements
* diameter : float value, detail the diameter of created elements
* projectedArea: float value, detail the projected area of created elements
* normalDragCoeff : float value, detail the normal drag coefficient of created elements
* tangentialDragCoeff : float value, detail the tangential drag coefficient of created elements
### Function
**creationElement(parameters)** : 

Parameter : 
* parameters : a dictionary which contain a key named "mass" linked to float value

this function return a massDependantElement with the specified mass

