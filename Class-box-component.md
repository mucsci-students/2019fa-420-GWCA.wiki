# Class box component

***
## Front-end
The front-end is the actual class box that will be generated in the DOM inside class-area. The name is displayed with the [variable](https://angular.io/guide/displaying-data) passed in by the user. The variables are a list of variables passed in by the user and displayed with a dynamic length using [ngFor](https://angular.io/guide/displaying-data). The methods are the list of variables passed in by the user, and dynamically displayed also using ngFor.
   * Note: This has been updated to use [Angular Material's card](https://material.angular.io/components/card/overview) for a better UX.
## Back-end
### Variables
* `name` => name of class input by user
* `variables` => array of strings (the list of "variables" input by the user)
* `methods` => array of strings (the list of "methods" input by the user)
* `source` => jsPlumb endpoint settings for the source of the connection
* `target` => jsPlumb endpoint settings for the target of the connection
* `service` => the variable that stores the service "back-end"
* `id` => sets the id of the class for JsPlumb, this is for getting the proper class.
* `edit` => this helps determine what the user is trying to edit, either variables or methods
* `editorVariables` => this is what is displayed in the editor (variables) for the user to edit inside the class box
* `editorMethods` => this is what is displayed in the editor (methods) for the user to edit inside the class box
### Lifecycle hooks
* `ngOnInit`: sets the variables (name, variables, methods) by getting them from the backend by finding the class in the class array
* `ngAfterViewInit`:
  * waits 100 milliseconds and then finds the class in the DOM and makes it draggable by calling jsPlumb's draggable function. 
  * searches for each class box and increments the left and top style to seperate the boxes on init.
  * adds the source and target endpoint to the class.
  * calls `autoConnect()`, which checks the variables and methods and checks to see if the type of these already exists and creates a compositional relationship. (**Note: this does this before it allows the user to define the type of connection, this is intentional)**
  * binds the connection observer to have 2 special purposes besides normal: can't have self-connections and make a popup appear so the user can specify a "type" of connection
    * there are switch statement to check the color of the line that is passed, which defines the type of UML connection, overlays are added based on the value.
* `ngAfterViewChecked`:
  * this checks if the editor for the class is open, by searching the DOM for the editor class.
  * if it exists, it gets the position of the class box dynamically, and sets the position of the editor so it overlays the methods or variables, based on the edit variable.
* `ngDoCheck`:
  * listens for insertions into the allClasses array, and then will allow for updates into the view (controller)
  * calls `updateValues()`, this function just finds the class in the backend with `findClass` and updates the variables and methods

***

### Functions
* `pullVariables` : sets editorVariables to the variables joined together and separated by commas (same as creation), and sets edit to variables (for the editor placement)
* `pullMethods` : sets editorMethods to the methods joined together and separated by commas (same as creation), and sets edit to methods (for the editor placement)
* `editVariables` : after the user is done editing variables, the editVariables sets the variables in the allClasses array the same way as creation, and calls updateValues to make sure the back-end is updated. Finally, setting edit to empty (closing the editor, since it is opened with an ngIf).
* `editMethods` :after the user is done editing methods, the editMethods sets the methods in the allClasses array the same way as creation, and calls updateValues to make sure the back-end is updated. Finally, setting edit to empty (closing the editor, since it is opened with an ngIf).
* `trackVariables` : just returns the variables, this is used to [dynamically update ngFor](https://angular.io/api/common/NgForOf) class variables
* `trackMethods` : just returns the methods this is used to [dynamically update ngFor](https://angular.io/api/common/NgForOf) class methods