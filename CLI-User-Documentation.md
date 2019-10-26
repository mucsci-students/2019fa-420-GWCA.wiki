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