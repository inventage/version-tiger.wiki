Besides the Eclipse plugin, the tool is also usable with a command line interface (CLI), to be controlled with a rich command language. This language is described in more detail on the [[Batch File Usage]] page.

The CLI offers three modes of operation:

* an interactive mode,
* the execution of batch files on the console, and
* the execution of batch files in the Eclipse workspace.

Read more about these modes in the following chapters.

## Installation

Download the tool's CLI JAR file `com.inventage.tools.versiontiger-cli.jar` from the download site:

> https://github.com/inventage/version-tiger-repos/tree/master/cli
    
or just use this direct download link: 

> https://github.com/inventage/version-tiger-repos/raw/master/cli/com.inventage.tools.versiontiger-cli.jar
    
You may put it into an arbitrary directory. Usually, you want to keep it in the vicinity of the projects you're versioning.

## Using the interactive mode

To start the interactive mode, just execute the JAR without parameters:

    $ java -jar com.inventage.tools.versiontiger-cli.jar

You may now enter commands according to the rules in [[Batch File Usage]]. For the help screen, just enter 'help' and press return.

[[terminal_cli.png]]

## Executing batch files on the console

Assuming you have a batch file *myVersionings.versiontiger* at hand (for syntax and hints see the [[Batch File Usage]] page). Execute the JAR file with your batch file as argument:

    $ java -jar com.inventage.tools.versiontiger-cli.jar myVersionings.versiontiger
    
The operations declared in the file are subsequently executed.

## Executing batch files in Eclipse

If there lies a file with the extension *.versiontiger* in a project in the Eclipse workspace, right-clicking on it yields the entry 'Run versioning commands...'. Click on it to execute the contents of the file.

[[run_versioning_commands_context_menu_entry.png]]
