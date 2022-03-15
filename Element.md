# Element
## Concept
Element is an abstract class.

Element represent all the different parts which can be assembled on a mooring.

Element are connected by Link, an Element can have one or none link before and none or multiple link after.

this elements only have generic parameters and theirs depends of its factory.
## Parameters
Most of the parameters are contains on their factory but with the `@property` their can be access as if their are contained on Element
* name : name of the element
* category : category of the element
* image file : link to the image file
* mass : mass of the element
* length : length of the element
* projectedArea : area projected of the element
* normalDragCoeff : normal coefficient of drag
* tangentialDragCoeff : tengential coefficient of drag

* before : the link placed before the element
* after : list of link placed after the element

## Function

**addAfter(newLink)** : 
Parameter : 
* newLink : new link to add on the list of following links

This function add the link to the after list

***


**removeAfter(removedLink)** : 
Parameter : 
* removedLink: new link to remove of the list of following links

This function remove the link if it was on the list
