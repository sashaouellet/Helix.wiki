### Introduction

The Helix system can be configured via a config file specified by the path set by the HELIX_CONFIG environment variable. A default configuration file with examples is provided alongside the Python libraries you will download. The configuration file is separated into sections, denoted by square ([]) brackets, i.e. [Formatting].

### Formatting Section
<dl>
  <dt>dateformat</dt>
  <dd>A certain format specification for how timestamps will be handled by the system. Do not modify prior to consulting http://strftime.org/</dd>
  <dt>versionpadding</dt>
  <dd>The number of digits to pad file versions that are published with.</dd>
  <dt>framepadding</dt>
  <dd>The number of digits for frames that will be expected for sequences published by the system.</dd>
  <dt>sequenceshotpadding</dt>
  <dd>The number of digits to pad sequence and shot numbers with.</dd>
</dl>

Example:
```
[Formatting]
dateformat = %m%d%y-%H:%M:%S
versionpadding = 4
framepadding = 4
sequenceshotpadding = 4
```

### Permissions Section

Permissions are a way to limit certain groups of users from executing actions. You can create user groups and place (by username) users into that group. The group is then assigned a list of commands they are able to execute. For example, you probably don't want every user to be able to **rmshow** (delete a show). 

If the system encounters a user that has not been explicitly been assigned to a group, the group **defaultgroup** is used, and the commands given to this group are applied to the particular user.

Define a new group by:
1. Adding a line under the [Permissions] header with something like `someGroup = ['pop', 'mke']`
2. The list of comma-separated items within the square brackets denotes the commands that will be available to that group. You can use an asterisk (*) to represent **all commands** (rather than having to type out every single one). **someGroup** is the name of the group, important for the next step.
3. Add another line with: `groupNameusers = ['bob', 'billy']`
4. The name of the group you used earlier must then be proceeded by the word "users" as the first part of the line. The comma-separated list is then the usernames of people that will be a part of the group.

Example:
```
[Permissions]
# Super user
admin = ['*']
adminusers = ['souell20', 'gilard20']

# Default group everyone is in
defaultgroup = ['pop', 'mke', 'get', 'pub', 'pwe', 'els', 'elements', 'shots', 'seqs', 'sequences', 'shows', 'help', 'h', '?', 'help']

# TD can remove elements
td = ['pop', 'mke', 'get', 'mod', 'pub', 'pwe', 'rme', 'els', 'elements', 'shots', 'seqs', 'sequences', 'shows', 'help', 'h', '?']
```

### Executables Section
This section defines where the Nuke, Maya, and Houdini executable locations are located. This enables Helix to open the applications while setting necessary variables for the artist.

Example:
```
nuke = /usr/local/bin/nuke
maya = /usr/autodesk/maya2018/bin/maya2018
houdini = /opt/hfs16.5.268/bin/houdini
```

### Elements Section
This sections defines settings for how elements are treated in the system. Currently, this is only for defining the default extensions associated with particular element types. To set a default file type for any element type, add a line underneath the [Elements] header with `default_ext_elementType = extension`, i.e. `default_ext_prop = obj` will set the default type for props to be OBJ.

Example:
```
default_ext_prop = obj
default_ext_character = obj
default_ext_camera = fbx
default_ext_plate = exr
default_ext_nuke = exr
default_ext_effect = abc
default_ext_set = obj
default_ext_texture = tif
```