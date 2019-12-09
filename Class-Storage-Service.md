# Service (class-storage):

***
## High Level:
This is what is referred to when I discuss adding/removing features to the back end of our project. It's extremely important to understand that the majority of the data manipulation in this project involves this file (class-storage.service.ts), dialog-test.component.ts, and dialog-test.component.html

## Interfaces:
fullClass is our interface for the service. This is ultimately an array of "classes", and is where classes live when they're created. 

### Data inside fullClass (each class's data in the model)
* name: just the class name **displayed**
* methods: the array of strings, that stores methods **displayed**
* variables: the array of strings, that stores the variables **displayed**
* connections: stores connections so on switch from GUI to CLI, we can keep track of connections in the form of[source,endpoint,type]. Also, allows us to redraw previously made connections on switch **displayed in JsPlumb**
* position: an array of strings, that stores the x,y coordinates of the class-box so we can redraw previously dragged position. **displayed by position/CSS**

## Class:
### Variables:
* `allClasses` => instantiation of our fullClasses interface

      
## Constructor:
All we do here is initialize allClasses to be empty. We **always** start with an empty diagram, so
this should make sense 

## Functions:

* `findClass`:
finds the class by name in the list, returns the class
* `findClassIndex`:
find the class by name in the list, returns it's index
* `revertLeftShift`: 
called to revert the leftShift of the class boxes, so they don't go off screen on generation
* `reinitializeConnections`: 
gets all of the class boxes in the DOM, and reinitializes them with everything they need (endpoints and connections)
* `createNew`: 
inserts into the allClasses array (front) with the new class data, this is used for both new and edit. Then the removes the duplicate class data in the array (in the edit functionality)
* `removeClassByIndex`:
takes in the index of a class to be removed, and then removes said class using array.splice()
* `getName`:
takes in a class and returns the name
* `getMethods`:
takes in a class and returns the methods
* `getVariables`:
takes in a class and returns the variables
* `getConnections`:
takes in a class and returns the connections
* `getPosition`:
takes in a class and returns the position
* `setPosition`:
takes in a class and an x,y to store the coordinate for redrawing in the same location
* `generate`:
returns the 1st class in allClasses, this is because new classes are inserted into the front of the array
* `removeAttribute`:
Takes in a class, the type of attribute, and the index of said attribute. This removes the target attribute. The "attribute" parameter simply tells the function if it should look in the methods or variables array
* `removeAllAttribute`:
This takes in a class, and an attribute type. It purges all attributes of the passed in type from the class.
* `import`:
takes in an event (change) and finds the inputted file from the GUI/CLI, reads the yml file and replaces the contents of the allClasses array with the file contents
* `export`:
calls js-yaml's [safeDump](https://www.npmjs.com/package/js-yaml#safedump-object---options-) function on the contents of the allClasses array. Then creates a link with the href being the metadata for the yml file along with the yaml converted allClasses array contents, and the name (download) of the file being data.yml. The function then clicks on the link and downloads the file. (Note: the link has it's css display set to hidden so it doesn't show)
Takes the contents of the allClasses array and 