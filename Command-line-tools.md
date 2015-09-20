# Command line tools

For convenience, provided are some command line tools to assist with development.

## Scripts/GameGen.py

Will initialise and setup a new repository for a game project.

Usage example:

    python PathTo/Psybrus/Scripts/GameGen.py --name MyGame --branch develop

* --name/-n - Game name. Will create a folder of the same name in the current working directory, and use that as the project root.
* --branch/-b - Branch of Psybrus to use. If omitted, it will take the current commit and be detached from head. Recommended to specify 'develop' if you wish to get regular updates, or do development on Psybrus features.

Once this script runs, it will initialise a new git repo, copy in template game files, and clone Psybrus and its submodules into the project. This should be in a state where it can be built for all platforms using the provided scripts and utilities.


## Scripts/ProjectGen.py (In game, ProjectGen.bat/ProjectGen.sh)

Used to generate projects to build your game. Will generate GNU Makefiles for most platforms, and a Visual Studio solution for the Windows build.

Provided in the root of your game project should be ProjectGen.bat & ProjectGen.sh. These are provided as a shortcut to launch the script.

Usage example:

    python PathTo/Psybrus/Scripts/ProjectGen.py --toolset windws-vs-v140

## Scripts/Build.py (In game, Build.bat/Build.sh)

Used to bui