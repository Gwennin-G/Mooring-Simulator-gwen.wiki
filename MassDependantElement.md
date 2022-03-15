# MassDependantElement
## Concept
MassDependantElementInherit of Element
it manage specificity of Element which don't have modifiable element such as anchors.

As other elements most of its parameters are generic and depends of its factory.
## Parameters
### Readable and Writable
* mass: float value, detail the mass of this element.
### Only Readable
* name : String value, detail the name of its type of element
* category : String value, detail the category of this element
* imageFile : String value, detail the image file location of this element
* length : float value, detail the length of this element
* diameter : float value, detail the diameters of this element
* projectedArea : float value, detail the total projected area of this element
* normalDragCoeff : float value, detail the normal drag coefficient of this element
* tangentialDragCoeff : float value, detail the tangential drag coefficient of this element
## Function
**UnmodifiableElement(factory, mass)** :

Parameters : 
* factory : the factory which create this element
* mass : the mass of this created element

This function return a new specified element.