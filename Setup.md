### Introduction

There are a few environment variables and files that need to be created prior to initially using Helix. All of the data for the system is held in a JSON file, which ideally lives on a network drive that can be accessed by everyone using the system (i.e. a collabspace).

1. Create the "database" JSON file (i.e. "db.json") and place it in the shared network drive. Keep in mind for later what the full path is to this file. This just needs to be an empty text file with the **.json** extension.
2. Create an empty file that will represent the config file for the system. Call it something like **config** (no extension needed).
3. Set environment variables. This should probably be done via a .bashrc, or something of the sort that gets sourced by the terminal you will be running Helix through.

### Necessary Environment Variables
* HELIX_HOME - The path to the root of the directory structure where all assets will live. This again should be on a network drive so all people working on the project(s) can access it.
* HELIX_PYTHON_PATH - The directory containing all the supporting Python libraries (what you download from here)
* HELIX_BIN - The directory containing the bash scripts for Helix (also downloaded from here)
* HELIX_WORK - The directory where the **work** files live. Work files are assets/elements that are in progress and haven't been published yet.
* HELIX_RELEASE - The directory where published files will be placed. Artists are meant to reference the necessary elements for their work from this location.
* HELIX_CONFIG - Path to the configuration file you made earlier. Click [here](https://github.com/sashaouellet/Helix/wiki/Configuration) for help on editing the configuration file.
* HELIX_DB - Path to the database (**.json**) file you made earlier.
* HELIX_HELP - Path to the help text file, downloaded from here.

Once these are set, you should also append $HELIX_BIN (%HELIX_BIN% on Windows) to your PATH variable. This enables you to type **helix** on the command line to initiate the system.

You are now ready to [create your first show](https://github.com/sashaouellet/Helix/wiki/Creating-a-Show)!
