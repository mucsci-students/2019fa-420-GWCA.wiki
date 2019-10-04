# Class area component

***
## Front-end
The front-end is just made up of the buttons that when clicked will call the angular material dialog component, with the openDialog() function. The buttons will pass in a different corresponding value so the dialog will be populated with different forms, based on the needs of the button.
There is also a Switch to CLI button that is wrapped in a link tag to tell the router to navigate to the CLI component.
## Back-end

***
### Variables
* SwitchToCLI => a variable that helps keep track of when the class boxes should be drawn. (This fixes an error when switching back to GUI from CLI.
* dialogRef => The variable that stores the Angular Materials dialog component
* classBoxes => Stores the list of components (locally) so that they can all be generated in the view by the component factory
* ref => Calls the [ViewChild](https://angular.io/api/core/ViewChild)angular function that looks for a decorator in the HTML and gathers the children.
*iterableDiffer => calls Angular's [IterableDiffer](https://angular.io/api/core/IterableDiffer) function and helps create the listener for insertions into the back-end array.
* resolver => Angular's [ComponentFactoryResolver](https://angular.io/api/core/ComponentFactoryResolver), this helps generate components dynamically in the view
* service => Pulls in the class-storage service, so we can read and write to the back-end
* dialog => Part of the Angular Material dialog, this helps create the dialog.
* iterableDiffs => Angular's [IterableDiffers](https://angular.io/api/core/IterableDiffers)function, this also helps listen for insertions into the back-end array
* router => Gets access to the router, so we can navigate or listen for navigation.
### Functions
