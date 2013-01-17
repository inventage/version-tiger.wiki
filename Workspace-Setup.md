Learn on this page how to set up a local instance of the Version Tiger project for development. We're assuming you're using an own Eclipse workspace for this project and that you're using a linux operating system.

## 1. Prerequisites

### Install software

You need the following software installed on your system to start development:

* Oracle Java Development Kit (JDK) (> 1.6)
* Maven (>2)
* Git

The JDK can be acquired here: http://www.oracle.com/technetwork/java/javase/downloads/. Consult the following manual for installation: http://www.oracle.com/technetwork/java/javase/install-linux-64-self-extracting-142068.html.

The latter can be installed like this:

    $ sudo apt-get install maven git


### Prepare workspace

We suggest that you're using a dedicated workspace for this project. From now on we assume that your workspace has the following path:

    /home/user/projects/version-tiger/workspace

### Prepare Eclipse IDE

If not yet done, acquire an up-to-date Eclipse instance from http://www.eclipse.org/downloads/ and install it. If you're taking the 'Eclipse Classic' flavour, it has the plugin tools already installed.
We suggest that you're using a dedicated Eclipse instance for development of this project, so your other instances don't get cluttered with more plugins and vice versa. Regarding our assumed workspace location, the following path would be a nice place for your Eclipse installation:

    /home/user/projects/version-tiger/eclipse
    
Start Eclipse and set up the previously prepared workspace.

For development, you need the following plugins in Eclipse. Install them if they aren't there yet.

* Eclipse plug-in development environment

From the marketplace:

* EGit -- An Eclipse Git Team provider in pure Java
* m2e -- Maven Integration for Eclipse

Maybe you also need to set the right installed Java in 'Window -> Preferences -> Java -> Installed JREs' ff.

## 2. Acquire source code

Then we're going to get the source code. For that purpose, we change to the workspace and clone the repository:

    $ cd /home/user/projects/version-tiger/workspace
    $ git clone https://github.com/inventage/version-tiger.git
    $ cd version-tiger

We now have the subprojects lying in the following directory:

    /home/user/projects/version-tiger/workspace/version-tiger

## 3. Build project

The project is built with maven. Assuming we are now in the project root, we change into the build directory and build the project with this commands:

    $ cd versiontiger.build
    $ mvn clean install
    
The build process is needed for generation of some code. It first downloads all desired artifacts and then starts to build the project.

## 4. Set up project in Eclipse

### Import

Start your eclipse instance if not yet done so:

    $ /home/user/projects/version-tiger/eclipse/eclipse
    
Select 'File -> Import...' and choose 'General -> Existing Projects into Workspace'. As root directory, choose 

    /home/user/projects/version-tiger/workspace/version-tiger
    
This causes all projects being listed in the list of projects, already checked. Click 'Finish'.
    
### Select target platform

Open the 'versiontiger.target' project and double-click on the 'versiontiger.target' file. This is the target definition of the project. Click on the 'Set as Target Platform' link in the upper right. This causes Eclipse to fetch the needed artifacts.

After some minutes of dependency fetching and calculation -- a good time for a coffee -- there shouldn't be anymore errors in the projects.

## 5. Start sample

You can now start a sample Eclipse instance where the plugin is already installed. For doing so, right-click on the main project 'com.inventage.tools.versiontiger' and select 'Run as -> Eclipse Application'.

A second Eclipse instance comes up. There, create a new project 'test' and place a 'pom.xml' file in the project root, e.g. this one:

    <project>
	    <artifactId>test</artifactId>
	    <name>My first project</name>
	    <version>1.2.3-SNAPSHOT</version>
    </project>

Now right-click on the 'test' project and select the 'Update version...' operation. In the VersionTiger dialog, for example select the 'increment major and set to snapshot' operation and hit 'Finish'. The version in the POM file should now have changed to *2.0.0-SNAPSHOT*.
    
    
    
