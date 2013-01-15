Once the eclipse plugin was successfully installed, there appears a new context menu item on projects: "Update version...".

[[update_version_context_menu_entry.png]]

If you click on this entry, the plugin dialog appears, showing the projects of your universe and the instruments to change their version:

[[update_version_dialog.png]]

After you set up the universe and version operation, hitting the 'Finish' button starts the version update process. See below for more details on settings.

## Project Universe

The project universe is the set of projects considered for dependency calculation. This means that if you select a project for version update, and there are references to it in other projects in the universe, these references get updated even if the other projects haven't been selected explicitly. 

To prevent such dependency updates on certain projects, you need to take them out of the universe. By default, there is only the so called 'workspace universe' present -- the universe containing all projects in the current workspace. To define an own universe, see the page [[Own Universe Definitions]].

## Version operation

Select one of the options provided below to define the exact operation to be performed on the selected projects:
* **Release**: Removes qualifiers from versions.
  E.g.: *1.2.3-SNAPSHOT gets 1.2.3*
* **Increment major/minor/bugfix and set to snapshot**: Increments the selected version part and adds a qualifier if there isn't already one.
  E.g.: *2.0.0 gets 2.0.1-SNAPSHOT*
* **Set version manually**: Lets you freely choose the version, as long as it matches the OSGI version pattern: *n[.n[.n]][-SNAPSHOT]*



