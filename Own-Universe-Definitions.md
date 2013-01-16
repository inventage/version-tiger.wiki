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

To make your self-defined universe available to the tool, you need to provide its location as a preference. Open the Eclipse Preferences ('Window -> Preferences'), search for the 'Versioning' list entry, and add your xml file with the 'Add...' button. For the file being accepted, all locations need to point to valid directories.

[[preferences_versioning.png]]
