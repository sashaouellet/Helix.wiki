### Creating elements
Creating elements is core to the system, as publishing will revolve around working on a particular element.

#### Via command line
To create an element on the command line, you must first `pop` into a show to notify the system what Show you are trying to work on:

`pop <showName>` (you can also use a show's alias in place of showName).

Then, you can create an element using the `mke` command (type `mke -h` for help on the syntax). By default, elements will be created at the "Show-level." Specify the element type (one of: set, prop, character, texture, plate, effect, camera) and the element name. See [Advanced Element Creation](https://github.com/sashaouellet/Helix/wiki/Elements#advanced-element-creation) for more information on the options you have here.

Example:

`mke prop aRandomTable` (Makes a prop element at the show level called aRandomTable)

`get prop aRandomTable` (Gets the prop you just made so you can perform actions on it)

`pwe` (Prints what element you have "gotten" and are currently working on)

Note: Elements within a container (i.e. the Show, or a specific shot, etc. cannot have the same type **and** name)

#### Via the UI

1. Connect to the database via `File > Connect to database...`
2. In the column view, highlight the container you want to create the element under. Column 1 is Shows, Column 2 is the sequences under a show, and Column 3 is the shots under a sequence.
3. Go to `File > New > Element`
4. Select the name, and select the element type from the dropdown menu. See [Advanced Element Creation](https://github.com/sashaouellet/Helix/wiki/Elements#advanced-element-creation) for information about what the **Nameless** option means.
5. The element should now be visible in the bottom table when highlighting the container your highlighted prior to creation.

#### Advanced Element Creation

In some cases, it doesn't make sense to create elements at the show level. Take a Camera element type for example. This sort of element would probably live at the Shot level, under the shot it is used for. To do this via command line, we have to pass 2 additional flags to specify a more granular container for the element.

* `--sequence (-sq) <sequenceNumber>`
* `--shot (-s) <shotNumber>`

Example:

`mke camera MyCamera --sequence 400 --shot 100` (Makes a camera called MyCamera in Shot 100 of Sequence 400)

`mke camera MyCamera -sq 400 -s 100` (Shorthand for the above command, achieves the same thing)

Via the UI, creating a camera in this specific shot is as simple as highlighting Shot 100 in the column view prior to going to `File > New > Element`