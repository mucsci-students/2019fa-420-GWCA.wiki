# GWCA's UML Editor

***

## Setup

***
1. Most importantly, to make sure that the code runs with the necessary libraries, run **npm install**. This will download all the necessary files into a node_modules folder.
   * **Note: This could also fix unknown errors, due to missing packages or the current packages being out of date**
2. If Angular CLI isn't installed on your local machine, run the command **npm -g install @angular/cli**
3. **Make sure to pull down before adding new code**, the export button component has come back multiple times...
   *You can force this using `git reset --hard origin/develop`, **this will remove local changes**, but if you do this before starting, you should not have a problem.
4. Run the code with ng serve
## FLOW

***
1. Angular has a certain way it composes its components, where it is like a tree structure, where anything in a parent component is accessible by the child components.
2. The "top" of the tree is always the app.module. In our application, the app.module just holds are router outlet, which just helps traverse between the main components.
3. There are currently two routes: the class-area component and the CLI component. The class-area component (GUI) will be routed to by default, so anything other than the specific route to get to the CLI will lead to the class-area component.
4. Starting in the class-area component, this is the area with the GUI part of our application, all of the buttons, fields, and class boxes will be created here.
5. The main part of the class-area component, is the buttons that when clicked will call Angular Material's dialog component with a variable of the type of dialog to generate.
6. This will call the dialog-test component, the dialog test component will take in the input variable and through the use of a [ngIf](https://angular.io/api/common/NgIf), the dialog will be populated with the form that corresponds with the button.
7. If new is pressed, the user will be able to input a name, variables, and methods. On submit, the class will be dynamically created using [Angular's component factory](https://angular.io/api/core/ComponentFactory). 
8. The class-box component will be called and will populate with the variables pulled from the class-storage service.
9. The class-storage service is where we hold all of our back-end functions and variables. This is where we keep an interface that holds all the information for classes (name,variables, and methods) and a list of all of our classes. The function createNew() is called with the name, variables, and methods passed in to create a class with the interface and push into the class array.
10. If the edit button is pressed, initially you will see a select menu that is populated by all of the classes in the DOM. The data is collected by searching for all of the "class-box" classes in the DOM and using an [ngFor](https://angular.io/guide/displaying-data) to generate all of the select options dynamically. The user can choose a class, and then submit there choice.
11. Then the class-area searches the DOM for the ID associated with the class (the ID is set to be the name of the class). The same form as the new will be generated, and the input fields will be populated with the values allowing for changes. Finally, the back-end (class-storage service) will be updated with the new values.

***

## JsPlumb

***
1. JsPlumb is how our project will handle the GUI view of the connections
2. All our connections are handled by the user, through JsPlumb's [endpoints](https://community.jsplumbtoolkit.com/doc/endpoints.html) the user will just drag and drop the arrow connection from one class to another. All classes are allowed to connect with each other, with the exception that classes can't connect to themselves.
3. The connections can be distinguished from one another by selecting the type from a popup menu. The selection will change the color of the connection line.
4. Inside of JsPlumb's addEndpoints call, you will notice that there are uuids. The uuids give a specific name to the endpoint, so that when we re-connect for one of various reasons... We can pass in uuids instead of elements, to allow for connections to redraw from the same endpoints.
5. There are two ways to remove the classes we have:
   1. You can use [``jsPlumb.reset()``](https://community.jsplumbtoolkit.com/doc/removing.html), this will remove all connections, endpoints, and bindings. This is what I used, since it is easier to just redraw when needed.
   2. Otherwise, you can use ``jsPlumb.remove()``, this removes the endpoints, connections, and the element itself (only for that element). I didn't use remove because this would complicate the logic, since you would have to search the back-end for a single class and then redraw it anyway.
6. Note: The JsPlumb docs aren't great... there might require some extra searching for working answers, sorry about that.
7. We are using JsPlumb community, not toolkit. The community version is free, and the toolkit is not. Link to the docs: [JsPlumb community](https://community.jsplumbtoolkit.com/doc/home.html)
***

## File Upload

***
1. File uploads take in a yaml file format. The upload is restricted to files of mime type 'application/x-yaml' or 'text/yaml'. This doesn't prevent uploads of other types, but does prevent the default file explorer on most machines from displaying unsupported file types. Making it harder to upload invalid data might reduce risk of web app breakage.
2. The component itself is an input of type file that is set using CSS's ``display: none``. This is then clickable through the use of a label, which simulates a click on the element. This is listed inside of a button that calls the dialog.
3. The file is sent to the TypeScript through use of the ``$event.target.files`` array. It is opened using JavaScript's standard FileReader object. An onload variable is set to the anonymous function that saves the data into the ``service.allClasses`` array.