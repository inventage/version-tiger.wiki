The notion of a universe is used to define the set of projects considered for dependency updates. By default, there is the 'workspace universe' which contains all projects currently in the Eclipse workspace. You can define own universes by creating an xml file listing them and adding this xml file in the settings as new universe.

## Project universe definition file format

The project universe definition file format is an xml format containing a 'projectuniverse' parent node holding a number of 'project' nodes. It exhaustively describes a universe. See the following example of such project universe definition file:

    <projectuniverse name="My Project Universe">
        <project location="/home/me/workspace/com.inventage.project.plugin1" />
        <project location="/home/me/workspace/com.inventage.project.plugin2" />
        <project location="/home/me/workspace/com.inventage.project.plugin3" />
    </projectuniverse>
    
Store this information as xml file, e.g. *myProjectUniverseDefinition.xml*.

## Adding new universes via preferences

To make your self-defined universe available to the tool, you need to provide its location as a preference. Open the Eclipse Preferences ('Window -> Preferences'), search for the 'Version Tiger -> Universe definition' list entry, and add your xml file with the 'Add...' button. For the file being accepted, all locations need to point to valid directories.

[[preferences_universe_definition_dialog.png]]

## Using Eclipse workspace variables

You may use the known Eclipse workspace path variables in the universe definition XML file including:

* ECLIPSE_HOME
* PARENT_LOC
* PROJECT_LOC
* WORKSPACE_LOC

Use them enclosed in the ususal variable delimiters `${var}` for a given variable 'var'. For example, the above file looks as follows having the paths set relative to the workspace:

    <projectuniverse name="My Project Universe">
        <project location="${workspace_loc}/com.inventage.project.plugin1" />
        <project location="${workspace_loc}/com.inventage.project.plugin2" />
        <project location="${workspace_loc}/com.inventage.project.plugin3" />
    </projectuniverse>


Find more information in the respective Eclipse information page: [Eclipse documentation; Path variables](http://help.eclipse.org/juno/index.jsp?topic=%2Forg.eclipse.platform.doc.user%2Fconcepts%2Fcpathvars.htm).
