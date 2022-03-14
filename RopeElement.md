# RopeElement
## Concept
RopeElement Inherit of Element
it manage specificity of Element which the length parameter could by modified.

As other elements most of its parameters are generic and depends of its factory.
## Parameters
### Readable and Writable
* length : float value, detail the length of this element.
* lengthIsAutomatic : Boolean value, detail if the element's length could be modified automatedly
### Only Readable
* name : String value, detail the name of its type of element
* category : String value, detail the category of this element
* imageFile : String value, detail the image file location of this element
* mass : float value, detail the total mass of this element
* diameter : float value, detail the diameter of this element
* projectedArea : float value, detail the total projected area of this element
* normalDragCoeff : float value, detail the normal drag coefficient of this element
* tangentialDragCoeff : float value, detail the tangential drag coefficient of this element
* stretchCoeff : list of three float value, detail stretch coefficient of this element.
* breakingStretch : float value, detail the stretch supported before breaking
## Function
**RopeElement(factory, automatic, length)** :

Parameters : 
* factory : the factory which create this element
* automatic : the Boolean which detail if the modification is automatic
* length : the length of the element

This function return a new specified element.

