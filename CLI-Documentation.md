# Command Line Interface (CLI)

## Opening the CLI
To open the CLI, click **`Switch to CLI`** in the top-right corner of the screen. (The application opens in GUI mode by default.)

The diagram data will not be changed or erased. The position of the class boxes on screen will not be saved, and they will appear in their default initial positions upon return to the GUI.

# Implementation Details
The CLI is implemented using Xterm.js, a rather popular web terminal front-end

## Lifecyle hooks

- `ngAfterViewInit` is a [lifecycle hook](https://angular.io/api/core/AfterViewInit) function that is called once after the view is loaded.
  It contains the basic REPL code for the terminal.
  Each key pressed is logged to the console.
  If the ENTER key (keycode 13) is pressed, the current input line is passed to the `interpret` function and the terminal prints the return value from the command. (It clears the screen if the return value is an empty string, which is the return value of the `clear` function.) It then prints out a newline and the `>` prompt.

## Functions

- `addClass(line: string)` implements the add (`a <class_name>`) command.
This adds a "blank" class into the diagram (It only has a name, no vars or methods)

- `exportDiagram()` implements the export (`x`) command.
It is a wrapper function for `diagramToJSON()` in class-storage.component.ts, and outputs a JSON string representing the current diagram to the terminal screen.

- `grabClassNameFromInput(line: string)`
This will take in a line of CLI input and, 

- `help()` implements the help (`h`) command.
It prints a hard-coded help message with a concise list of CLI commands.

- `interpret (line : string)`
Each input line is passed to this function, which calls the appropriate function based on the first char of the input line

- `removeClass(line: string)` implements the remove (`r <class_name>`) command.
This crawls [allClasses](https://github.com/mucs420f19/GWCA/wiki/Service) for the supplied class name, grabs its index, and deletes the class at said index. 

- `viewDiagram()` implements the view (`v`) command.
It prints the current diagram to the screen in a human-readable format.
