# Command Line Interface (CLI)

## Opening the CLI
To open the CLI, click **`Switch to CLI`** in the top-right corner of the screen. (The application opens in GUI mode by default.)

The diagram data will not be changed or erased. The position of the class boxes on screen will not be saved, and they will appear in their default initial positions upon return to the GUI.

# Implementation Details
The CLI is implemented using Xterm.js, a popular web based terminal front-end

## Lifecyle hooks

- `ngOnInit` is a [lifecycle hook](https://angular.io/api/core/AfterViewInit) function that is called once after the view is loaded.
  It contains the basic REPL code for the terminal.
  Each key pressed is logged to the console.
  If the ENTER key (keycode 13) is pressed, the current input line is passed to the `interpret` function and the terminal prints the return value from the command. (It clears the screen if the return value is an empty string, which is the return value of `clear` in the interpret function) It then prints out a newline and the `>` prompt.

## Functions

* `add(line: string)` 
This implements the add command. When passed only a class name, it will generate a blank class with that specified named. This also supports flags `-v` and `-m` for adding variables or methods to existing classes.

* `cloneClass(line: string)` 
This implements the clone command. It takes an existing class as parameter 1 and makes a duplicate of it with the name specified by parameter 2. Our UML editor does not allow for classes with the same name to exist, so parameters 1 and 2 must be distinct values. If they aren't this function simply adds a class that is immediately deleted.

* `editClass(line: string)` 
This implements the edit command. It takes in a target class, and new values for both the variable and method arrays. It replaces the respective array values with whatever is passed in. 

* `exportDiagram()` 
This implements the export command. It is a wrapper function for `diagramToJSON()` in class-storage.component.ts, and outputs a JSON string representing the current diagram to the terminal screen.

* `grabClassNameFromInput(line: string)`
This will take in a line of CLI input and return the second parameter, which is usually a class name.

* `fullHelp()` 
This implements the help command. It prints a hard-coded help message with a concise list of CLI commands.

* `getBrowserName()`
This just takes the browser's user agent value maps it to a string. Nothing fancy.

* `interpret (line : string)`
Each input line is passed to this function, which calls the appropriate function based on the first parameter of the input line

* `man(command : string)` 
This implements the man command. It is called with the name of the command, and returns all possible formats for that command. It's really just my attempt at emulating *nix/*nix-like man pages in our CLI.

* `neofetch()` 
This implements the neofetch command. It is essentially just printing a string. It depends on `getBrowserName` for detecting the user's browser

* `openImport()`
This opens a modal so that export's JSON string could be pasted back in. It does not currently "import" anything, and is just the front-end of an unfinished feature.

* `remove(line: string)` 
This implements the remove command. If called for a class, this crawls [allClasses](https://github.com/mucs420f19/GWCA/wiki/Service) for the supplied class name, grabs its index, and deletes the class at said index. If called to remove an attribute, it uses the `removeAttribute` function in class-storage.service. If the wildcard (`*`) is supplied instead of a class name, it utilizes the `removeAllAttribute` function in our service instead.

* `updateAttribute(target: fullClass, value: string, field: string)`
This is a helper for the editClass function. It simply directs control flow between the editClass function, and it's logical endpoints of `updateVariables` or `updateMethods`.

* `updateMethods(target: fullclass, methods: string)`
This is a helper for `updateAttribute`, and by extension, `editClass`. It just replaces the data of a passed in class's methods array with the data specified in "methods"

* `updateVariables(target: fullClass, values: string)`
This is a helper for `updateAttribute`, and by extension, `editClass`. It just replaces the data of a passed in class's variables array with the data specified in "values"

* `viewDiagram()` 
This implements the view command. It prints the current diagram to the screen in a human-readable format.
