# Code format #
Indent with tab.<br>
Allman style indent.

Variables names: _['p' if it's a pointer](type)(variable name).<br>
Types: bool (b), int (i), GUIContainer (ctr), GUIButton (btn).<br>
Example: bool *_pbActive;

# Description files #

## config/opencity.xml ##
Set useful parameters of the game.

## src/globalvar ##
Store all the game's variables

## src/main.cpp ##
The entry game file. Manage controls, display, load and save, init globalvar, 

## src/city.cpp ##
The main file of the game. It's much of the logic of the game.
Manages the input handlers (keyboard and mouse) when it's in the game.

## src/layer ##
A layer's interface.

## src/buildinglayer ##
The layer that store the buildings.
It have a lot of useful methods for manage buildings.

## src/structure/* ##
All the structure of the game.
Buildings, hospital, trees, police station.

## src/renderer ##
Draw graphic elements in screen.

## Graphics elements ##

### src/guibar ###
The main buttom bar.

### src/guibutton ###
Button.

### src/guicontainer ###
A container where it store other gui elements, keep a hierarchic gui organization.

### src/guilabel ###
Show text.

### src/guimain ###
A gui father class that define gui elements common function.

### src/guiwindow ###
A window.

## Other files ##

### src/enum.h ###
Define all the enums.

# Importants methods and variables #

## City class ## 

### _eCurrentLayer ###
The current layer (buildings, water, gas, subway)

### _apLayer ###
Store all the layers.

### Display() ###
Display all the game.
