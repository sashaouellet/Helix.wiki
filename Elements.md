### Creating elements
Creating elements is core to the system, as publishing will revolve around working on a particular element.

#### Via command line
To create an element on the command line, you must first `pop` into a show to notify the system what Show you are trying to work on:

`pop <showName>` (you can also use a show's alias in place of showName).

Then, you can create an element using the `mke` command (type `mke -h` for help on the syntax). By default, elements will be created at the "Show-level." Specify the element type (one of: set, prop, character, texture, plate, effect, camera) and the element name. See Advanced Element Creation for more information on the options you have here.

Example:

`mke prop aRandomTable` (Makes a prop element at the show level called aRandomTable)

Note: Elements within a container (i.e. the Show, or a specific shot, etc. cannot have the same type **and** name)

#### Via the UI

1. Connect to the database via `File > Connect to database...`
2. In the column view, highlight the container you want to create the element under. Column 1 is Shows, Column 2 is the sequences under a show, and Column 3 is the shots under a sequence.
3. Go to `File > New > Element`
4. Select the name, and type from the dropdown menu. See Advanced Element Creation for information about what the **Nameless** option means.