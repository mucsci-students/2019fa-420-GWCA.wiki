# GUI Storage Service

***
The gui-storage service was created for the purpose of a (minor)refactor. It is also created for testing purposes so that there is a specific area for **non-class specific** gui functions.

***
## Variables
* `instance`: the current instance of the class boxes. This is for JsPlumb to keep track of IDs even after recreation
* `jsPlumbInstance`: This is the current instance of JsPlumb, this is created on each instance of the GUI.
* `common`: the common settings for endpoints created by JsPlumb
## Methods
* `revertLeftShift`: for changing back the left shift value when it passes a certain threshold. This helps keep class boxes seperated on creation.
* `addEndpoints`: takes in an id of a class box and adds the endpoints and makes it a target so connections can be created. This is called on class box creation and on shift from CLI to GUI.
* `bindConnections`: this function gives specific interactions with connections certain extra capabilities
   * connection: adds a dialog box to popup when the user adds an overlay to the connection to specify a UML specific type of connection
   * click: on click on the connection line you can change the type of UML specific connection it is. 
* `reinitializeConnections`: redraws all connections if previously created when switching from CLI to GUI.
* `insertConnection`: find the class in the back end and add connection data [source_endpoint,target_endpoint,type of connection]
* `updateConnections`: find all classes and connections in the DOM. Then returns  a list of connections to be passed into insertConnection.
* `connectionsUpdateWrapper`: wrapper to iterate through all the classes in the back-end and add the proper connections
* `deleteClass`: finds class and removes it in the DOM and back-end
