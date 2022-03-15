# HMI

this HMI should be incorporate on a more general HMI for the [project](https://github.com/jgrelet/Mooring-simulator-v2)

This HMI use the [PyQT5](https://pypi.org/project/PyQt5/) Library

## MainView

The MainViewis separeted on two views, on left MooringView, on right LibraryGraphicView
## LibraryGraphicView
LibraryGraphicView contains some DraggableWidget which represent some element to assemble on a mooring device
## MooringView
MooringView contains DropZone and every DraggableWidget dropped on this zone

## DraggableWidget
An Widget with a name and a image which can be drag and drop on a DropZone
## DropZone
Red Rectangle where a draggable Widget could be drop