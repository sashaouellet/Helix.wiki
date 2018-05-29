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

**Note:** Elements within a container (i.e. the Show, or a specific shot, etc. cannot have the same type **and** name)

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

These can then be retrieved with the `get` command with the same flags: `get camera MyCamera -sq 400 -s 100`

**Note:** `get camera MyCamera` will not work since this would look for a camera called MyCamera at the **show level**, rather than the shot level where we just made it.

Via the UI, creating a camera in this specific shot is as simple as highlighting Shot 100 in the column view prior to going to `File > New > Element`

**Nameless** elements are distinct in that their files live directly underneath the element type folder, rather than being created within a element name folder. This is useful for elements that represent footage plates. Footage plates would be created on a shot-by-shot basis, and don't necessarily have to be named, since we know what they are simply by their association with that shot. This then allows us to put the entire EXR sequence (or whatever other sequence) that represents the plate element's files directly in the **plate** folder found in the [shot's folder](https://github.com/sashaouellet/Helix/wiki/Folder-Structure#shot-folder). 

**Note**: Use nameless elements with care. Our example above gets quickly muddled if we decide that a shot should have multiple "nameless" plates, since all those files would now live in the same folder.

### Modifying Element Properties

Modifying properties is sometimes necessary for elements to behave properly in your particular pipeline. The system attempts to setup some good defaults, but every production will be different. The main importance for modifying properties will be when you want to publish a particular element. 

Say you have a prop called **MyTable** (at the show level) that needs to be published. When you made it, the element's property **ext** (**ext**ension) was set to the system's configured default for props (most likely **obj**). In this hypothetical situation, we'd be able to view what the value of this property is in the following way (via command line):

1. `pop MyShow` (pop into whatever show your element is in)
2. `get prop MyTable` (get the element to work on)
3. `mod ext` (**mod**ify the property **ext**. If no other values follow this second parameter, the value will be _retrieved_ instead of _set_)
4. The system prints the value of **ext**
5. We can change this to say, abc (Alembic), by doing `mod ext abc`

What exactly does the **ext** property do for us? Internally, the system uses the extension specified here when looking for what file in the element's directory to publish. See [Publishing an Element](https://github.com/sashaouellet/Helix/wiki/Elements#publishing-an-element) for more information. We can change this if we see that we are going to be handing off a different file type to the next part of our pipeline. Additionally, if this will now be a sequence of files (i.e. a bgeo.sc sequence), we can modify the property **seq** (which for props will default to _False_) to say _True_. Now, the system will expect a sequence of files and publish the whole sequence.

Currently, element property support is limited for the UI version of Helix. Users are only able to view the property values by either going to `Edit > Properties` while highlighting an element from the table, or double clicking the element in the table.

### Publishing an Element

Publishing is the critical part of even creating elements in the first place. All assets and work files that artists use to create their elements live in the element's work folder (a child of the directory specified by `HELIX_WORK`). The intended workflow is for artists to _reference_ other files from other elements they may need from the **release** directory. Files get transferred to the **release** directory when an element is published.

The folder structure is identical, however the element's folder contains only the final output file of the expected type of the element (i.e. **obj** or **exr**, whatever is configured in the config file). This file is named after the element's name. There is additionally a **.versions** folder that contains all the versions published for the particular element. The top level file is just a link to one of the versions in this folder. When an artist publishes or rolls back their element, the top level file's link is updated to reflect the version change.

#### Publishing via command line

1. `pop MyShow`
2. `get prop myElement`
3. `pub` (Publishes **myElement**. The system will look for a file in the element folder called `myElement.ext` where ext is the value shown when the user would type `mod ext`. If myElement's **seq** property is set to True, the expected files to be found are of the format: `myElement.####.ext`, where the frame padding is determined in the system configuration.
4. If the expected file(s) is not found, the system will alert you. Otherwise, the files are copied over to their respective location in the **release** directory structure. See [Folder Structure](https://github.com/sashaouellet/Helix/wiki/Folder-Structure) for more information.
5. You can rollback with the `roll` command. Passing a specific version number like: `roll --version 2` will move the element's version to the specified number.


#### Publishing via UI

1. Connect to the database
2. Navigate to your element's container, then right click the element in the table and select `Publish`
3. You can roll back versions in the same way, but select `Rollback...` from the right click menu instead
4. Select the version you want to change to in the Rollback menu