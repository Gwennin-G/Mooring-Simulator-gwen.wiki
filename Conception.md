# Conception
The goal of this new conception is to provide a adaptative structure for future evolution

![UML Representation of the conception](https://raw.githubusercontent.com/Gwennin-G/Mooring-Simulator-gwen/main/UML/MS2.png)

## Facade

Facade is the central class of this conception. It handle relation between the View part, the mooring and library model, and IO class.

## Element

[Element](https://github.com/Gwennin-G/Mooring-Simulator-gwen/wiki/Element) are separate on three distincts types:
* [UnmodifiableElement](https://github.com/Gwennin-G/Mooring-Simulator-gwen/wiki/UnmodifiableElement) : element which doesn't have adjustable parameters (Instruments, Shackle, ...)
* [RopeElement](https://github.com/Gwennin-G/Mooring-Simulator-gwen/wiki/RopeElement) : element with a modifiable length (Ropes)
* [MassDependantElement](https://github.com/Gwennin-G/Mooring-Simulator-gwen/wiki/MassDependantElement) : element with a modifiable mass (Anchors)

Elements contains only the modifiable parameters and a relation to their factory to access their generals parameters.
Every elements on a mooring are connected by [links](https://github.com/Gwennin-G/Mooring-Simulator-gwen/wiki/Link).

## Factory

Factories are constructor for element they contains every non modifiable parameters of the elements they can create.

Factory are separate on three types : 
* [UnmodifiableElementFactory](https://github.com/Gwennin-G/Mooring-Simulator-gwen/wiki/UnmodifiableFactory)
* [RopeElementFactory](https://github.com/Gwennin-G/Mooring-Simulator-gwen/wiki/RopeElementFactory)
* [MassDependantElementFactory](https://github.com/Gwennin-G/Mooring-Simulator-gwen/wiki/MassDependantFactory)


## Link

[link](https://github.com/Gwennin-G/Mooring-Simulator-gwen/wiki/Link)allow to handle relation between element on a Mooring device

## Mooring 

Mooring manage [Element](https://github.com/Gwennin-G/Mooring-Simulator-gwen/wiki/Element)

## MooringManagement

This class make an interface between mooring and facade.

## Library

Library contain and manage all the factory.

## LibraryManagement

This class make an interface between library and facade.