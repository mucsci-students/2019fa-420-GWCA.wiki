# Class box component

***
## Front-end
The front-end is the actual class box that will be generated in the DOM inside class-area. The name is displayed with the [variable](https://angular.io/guide/displaying-data) passed in by the user. The variables are a list of variables passed in by the user and displayed with a dynamic length using [ngFor](https://angular.io/guide/displaying-data). The methods are the list of variables passed in by the user, and dynamically displayed also using ngFor.
## Back-end
### Variables
* `name` => name of class input by user
* `variables` => array of strings (the list of "variables" input by the user)
* `methods` => array of strings (the list of "methods" input by the user)
* `source` => jsPlumb endpoint settings for the source of the connection
* `target` => jsPlumb endpoint settings for the target of the connection
* `service` => the variable that stores the service "back-end"
* `id` => sets the id of the class for JsPlumb, this is for getting the proper class.
### Lifecycle hooks
* `ngOnInit`: sets the variables (name, variables, methods) by getting them from the backend by finding the class in the class array
* `ngAfterViewInit`:
  * waits 100 milliseconds and then finds the class in the DOM and makes it draggable by calling jsPlumb's draggable function. 
  * searches for each class box and increments the left and top style to seperate the boxes on init.
  * adds the source and target endpoint to the class.
  * binds the connection observer to have 2 special purposes besides normal: can't have self-connections and make a popup appear so the user can specify a "type" of connection