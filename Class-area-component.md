# Class area component

***
## Front-end
The front-end is just made up of the buttons that when clicked will call the angular material dialog component, with the `openDialog()` function. The buttons will pass in a different corresponding value so the dialog will be populated with different forms, based on the needs of the button.
There is also a Switch to CLI button that is wrapped in a link tag to tell the router to navigate to the CLI component.
## Back-end

***
### Variables
* `SwitchToCLI` => a variable that helps keep track of when the class boxes should be drawn. (This fixes an error when switching back to GUI from CLI.
* `dialogRef` => The variable that stores the Angular Materials dialog component
* `classBoxes` => Stores the list of components (locally) so that they can all be generated in the view by the component factory
* `ref` => Calls the [ViewChild](https://angular.io/api/core/ViewChild) angular function that looks for a decorator in the HTML and gathers the children.
* `iterableDiffer` => calls Angular's [IterableDiffer](https://angular.io/api/core/IterableDiffer) function and helps create the listener for insertions into the back-end array.
* `resolver` => Angular's [ComponentFactoryResolver](https://angular.io/api/core/ComponentFactoryResolver), this helps generate components dynamically in the view
* `service` => Pulls in the class-storage service, so we can read and write to the back-end
* `dialog` => Part of the Angular Material dialog, this helps create the dialog.
* iterableDiffs => Angular's [IterableDiffers](https://angular.io/api/core/IterableDiffers) function, this also helps listen for insertions into the back-end array
* `router` => Gets access to the router, so we can navigate or listen for navigation.
### Functions
* Subscriptions:
  * Router:
    * `NavigationEnd`: listen for when the navigation is over
    * `NavigationStart`: listen for when navigation is beginning
  * `ngDoCheck`: [Angular's lifecycle hook](https://angular.io/guide/lifecycle-hooks) for listening for any change, ours listens for insertions into the back-end array.
    * `updateBackend()`: this function calls the function `createClass()` which generates the class information in the view.
    * `pruneArray()`: this function just removes duplicates in the back-end class array
  * `ngAfterViewInit`: after the view initializes, the jsPlumb stores the instance of the view (which will be called throughout the rest of the application), then `removeAll()` is called. This also gets the list of currently created classes and connections and re-initializes them. The allClasses array is then used to find the back-end and if the class box was dragged, there will be an x,y coordinate. This will redraw the class box in the previously dragged position.
    * `removeAll()`: removes all jsPlumb components in the DOM.
### Other Functions
* `openDialog`: the Angular Material open function that calls the dialog component, and tells the dialog which form to generate with the parameter
  * Listeners:
    * `afterClosed`: when the dialog is closed (normally, on submit), call the inside of the function.
    * `backdropClick`: when the dialog is closed (by clicking on the backdrop, not on submit), calls the inside of the function.
* `createClass`: calls the resolver variable and pushes the component factory to generate a "class" in the view
* `drop`: listens for when the array "classBoxes" is inserted into and then creates all the classes stored inside in the view.
* `updateStoredDiagram`: calls the backend diagramToJSON function.
* `insertConnection`: takes in a source and target, then searches the back-end array storing the classes for the source. The function then adds the connection to the class information in the form of [source,target,type].
* `updateConnections`: gets the list of connections for each endpoint, so that when redrawn the connections start and end at the same endpoints.
* `connectionsUpdateWrapper`: just a wrapper function for updating connections in the back-end 
* `updatePosition`: updates the backend class with the position (x,y), this allows for correct redraw on switch back from CLI.
