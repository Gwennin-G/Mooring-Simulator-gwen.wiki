# RopeElementFactory
## Concept
RopeElementFactory Inherit of Factory
this class manage specificity of creation of [RopeElement](https://github.com/Gwennin-G/Mooring-Simulator-gwen/wiki/RopeElement).
## Parameters
### Only Readable
* name : String value, detail the name of its type of created elements
* category : String value, detail the category of created elements
* imageFile : String value, detail the image file location of created elements
* massByLength : float value, detail the mass for one meter of created elements
* diameter : float value, detail the diameter of created elements
* projectedAreaBylength : float value, detail the projected area for one meter of created elements
* normalDragCoeff : float value, detail the normal drag coefficient of created elements
* tangentialDragCoeff : float value, detail the tangential drag coefficient of created elements
* stretchCoeff : list of three float value, detail stretch coefficient of created elements
* breakingStretch : float value, detail the stretch supported before breaking for created elements
### Function
**creationElement(parameters)** : 

Parameter : 
* parameters : a dictionary which contain a key named "length" linked to float value

this function return a RopeElement with the specified length and the automatic length boolean at true if the length is 0

