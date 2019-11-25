# Dialog-test component

***
## Front-end
The front-end of the dialog component is labelled with the input called from the specific button pressed. Each form is hidden inside a span with the [ngIf](https://angular.io/api/common/NgIf) decorator. This way only the correct form will display based on the button pressed.
## Back-end
### Variables
* `buttonPressed` => the name of the button pressed, so we can decide which form to use. The [@Input()](https://angular.io/api/core/Input) decorator is added so we can pass values into it from the HTML.
* `name` => the name of the form that is displayed so the application can differentiate the form title that is displayed
* `classNames` => a list of elements, used to populate the edit button form. The user can choose a class by its name from the available list in the DOM.
* `choice` => holds the choice of class the user chose in the edit button selection.
* `className` => a string that holds the name of the class, either inputted by the user or obtained from the DOM.
* `variables `=> a string that holds the input string for the variables (input by the user in new)
* `methods `=> a string that holds the input string for the methods (input by the user in new)
* `diagram `=> the entire list of values for a given class (used to create the JSON/YAML diagram.
* `connectionType` => stores the type of connection when the user changes/creates a connection type
* `exists` => checks to see if a class box exists or not
### Lifecycle hooks
* `ngOnInit`: sets the choice of class to none (in case it is set previously), and finds all the classes available in the DOM.
### Functions
* `search(name)`: finds the class in the list of classes based on the name passed in as a parameter
* `updateClass()`: updates the back-end when editing a class and removes the old instance of the class from the DOM.
* `insertData()`: puts the input class data in the back-end array with the inputted data from the user.
  * NOTE: since the methods and variables are displayed using ngFor, they can't take undefined data. This function checks for undefined data and displays **none ** instead.
* `importDiagram(diagram)`: takes the diagram variable and calls the back-end function jsonToClasses for the import button.
* `updateStoredDiagram()`: calls the back-end diagramToJSON function.
* `existenceCheck()`: checks to see if a class box name entered already exists