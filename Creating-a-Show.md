### Introduction

Once the system is setup, it's time to create a Show for people to work on. The system keeps track of a Show-->Sequence-->Shot hierarchy where Elements are allowed to "live" at any of these levels.

* **Show** - Represents the entire project, the film. It is the top level container for everything related to the particular project.
* **Sequence** - Represents a collection of shots. This could also be referred to as a **Scene**. A sequence will typically take place in one location/set.
*  **Shot** - The smallest component of time for a Show. This is a series of frames split from a sequence by camera cuts.
* **Element** - Could be referred to as an asset. An element is the actual piece of the Show any given artist is working on. A Nuke plate, camera, character, prop, etc. Most elements should live at the "Show level," meaning they exist for the whole show and don't change from shot to shot (even if they aren't in every shot/sequence). Things like ingested footage (a plate) or a camera would live at the "Shot level." It wouldn't make sense for a camera to live at the show level since its movement is unique to a particular shot.

For all the following documentation, methods for both command line use and UI use will be presented.

### Creating a show (command line)
1. Open a terminal and type, **helixcmd**. If this does not work, refer to how to properly setup your environment variables as described [here](https://github.com/sashaouellet/Helix/wiki/Setup).
2. You should see the **[HELIX]** prompt. Typing `mkshow -h` (or `mkshow --help`) will bring up the help dialog for making a show.
3. The only argument required for this command is the show's name. Type `mkshow myShow` to make a show called **myShow**. The database will automatically save. 

**Tip:** to create a show with a space in the name, you must surround the name with double quotes, i.e. `mkshow "My Show"`.

### Creating a show (UI)
1. Open a terminal and type, **helix**.
2. Go to `File > Connect to database...` and navigate to the .json file you setup as [described earlier](https://github.com/sashaouellet/Helix/wiki/Setup). You can skip this step by typing **helix $HELIX_DB** into the terminal instead of just **helix** (if you have properly setup all your environment variables).
3. Go to `File > New > Show`
4. A dialog will appear prompting you for the show name and aliases. Type in whatever you'd like for the show name. The **Aliases** field can be a comma-separated list of "aliases" that the show will be known as in the system. When artists are using Helix via command-line, it is a lot of times simpler to refer to a show by a shorter alias. The **Aliases** field is not required.
4. Hit `Create` when you are done.

