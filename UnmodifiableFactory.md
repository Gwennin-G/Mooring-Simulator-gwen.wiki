# UnmodifiableElementFactory
## Concept
UnmodifiableElementFactoryInherit of Factory
this class manage specificity of creation of UnmodifiableElement.
## Parameters
### Readable and Writable
* length : float value, detail the length of this element. If the length is change lengthIsAutomatic  change to false
* lengthIsAutomatic : Boolean value, detail if the element's length could be modified automatedly
### Only Readable
* name : String value, detail the name of its type of created elements
* category : String value, detail the category of created elements
* imageFile : String value, detail the image file location of created elements
* mass : float value, detail the mass of the created elements
* length : float value, detail the length of the element
* diameter : float value, detail the diameter of created elements
* projectedArea : float value, detail the projected area of created elements
* normalDragCoeff : float value, detail the normal drag coefficient of created elements
* tangentialDragCoeff : float value, detail the tangential drag coefficient of created elements
### Function
**creationElement(parameters)** : 

Parameter : 
* parameters : a dictionary which contain a key named "length" linked to float value

this function return a RopeElement with the specified length and the automatic length boolean at true if the length is 0



