# Command Line Interface (CLI)

## Opening the CLI
To open the CLI, click **`Switch to CLI`** in the top-right corner of the screen. (The application opens in GUI mode by default.)

The diagram data will not be changed or erased. The position of the class boxes on screen will not be saved, and they will appear in their default initial positions upon return to the GUI.

## CLI Overview

### Implementation
The CLI is implemented using NgTerminal (itself heavily dependent on xterm.js) to emulate a terminal in the browser.

### Basic command overview
The basic commands for the CLI are as follows:

```
a -> add a class
c -> clear the screen
e -> edit a class
h -> print help message
q -> quit and return to GUI
r -> remove a class
v -> view diagram
x -> export diagram
```
## Complete command documentation
### Add a class
The add class functionality is not currently implemented in the CLI.

### Clear the screen
Enter the following input into the terminal:

`> c`

The contents of the screen will be cleared.

### Edit a class
The edit class functionality is not currently implemented in the CLI.

### Print help message
Enter the following input into the terminal:

`> h`

A list of available commands will be displayed.

### Exit CLI and return to GUI
Enter the following input into the terminal:

`> q`

The program will switch to GUI mode. The diagram data will not be changed or erased.

### Remove a class
The remove class functionality is not currently implemented in the CLI.

### View diagram
Enter the following input into the terminal:

`> v`

All classes in the diagram, along with their methods and variables, will be listed on screen.

Representing the relationships between classes is not currently implemented in the CLI.

### Export diagram
Enter the following input into the terminal:

`> x`

The JSON string representing the current diagram will be displayed on screen.

### Import diagram

Importing diagrams is not currently supported from the CLI.
***
# Implementation Details

## Lifecyle hooks

- `ngAfterViewInit` is a [lifecycle hook](https://angular.io/api/core/AfterViewInit) function that is called once after the view is loaded.
  It contains the basic REPL code for the terminal.
  Each key pressed is logged to the console.
  If the ENTER key (keycode 13) is pressed, the current input line is passed to the `interpret` function and the terminal prints the return value from the command. (It clears the screen if the return value is an empty string, which is the return value of the `clear` function.) It then prints out a newline and the `>` prompt.

## Functions

 
- `interpret (line : string)`
  Each input line is passed to this function, which calls the appropriate function based on the first char of the input line

- `exportDiagram()` implements the export (`> x`) command.
  It is a wrapper function for `diagramToJSON()` in class-storage.component.ts, and outputs a JSON string representing the current diagram to the terminal screen.

- `viewDiagram()` implements the view (`> v`) command.
  It prints the current diagram to the screen in a human-readable format.

- `help()` implements the help (`> h`) command.
  It prints a hard-coded help message with a concise list of CLI commands.