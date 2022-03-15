# UnmodifiableElement
## Concept
RopeElement Inherit of Element
it manage specificity of Element which don't have modifiable element such as instruments.

this elements only have generic parameters and theirs depends of its factory.
## Parameters
### Readable and Writable
* length : float value, detail the length of this element.
* lengthIsAutomatic : Boolean value, detail if the element's length could be modified automatedly
### Only Readable
* name : String value, detail the name of its type of element
* category : String value, detail the category of this element
* imageFile : String value, detail the image file location of this element
* mass : float value, detail the total mass of this element
* length: float value, detail the length of this element
* projectedArea : float value, detail the total projected area of this element
* normalDragCoeff : float value, detail the normal drag coefficient of this element
* tangentialDragCoeff : float value, detail the tangential drag coefficient of this element
## Function
**UnmodifiableElement(factory)** :

Parameters : 
* factory : the factory which create this element

This function return a new specified element.