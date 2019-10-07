# Service (class-storage):

***
## High Level:
This is what is referred to when I discuss adding/removing features to the back end of our project. It's extremely important to understand that the majority of the data manipulation in this project involves this file (class-storage.service.ts), dialog-test.component.ts, and dialog-test.component.html

## Interfaces:
fullClass is our interface for the service. This is ultimately an array of "classes", and is where classes live when they're created. 

## Class:
### Data members:
* **allClasses** => instantiation of our fullClasses interface
* **generateComponent** => 
* **jsonString** => This field simply holds the stringified representation of our current diagram.
* **jsPlumbInstance** =>
* **currentContainerIndex** => 
      
## Constructor:
All we do here is initialize allClasses to be empty. We **always** start with an empty diagram, so
this should make sense 

## Functions:

### diagramToJSON:
This is a basic method that updates the jsonString field to represent our current diagram. This is
called whenever the "Export" button is clicked to ensure that we export the correct data.

### jsonToClasses:
This method takes in an exported diagram and builds it on the screen. In the event that the passed
in JSON is not of proper form, it will log an error to the console indicating the issue. All of our logic
for the import button is merely a wrapped call to this function.