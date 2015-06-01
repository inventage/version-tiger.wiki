The latest version of _Version Tiger_ is **1.3.1**.

New and Noteworthy
------------------

### 1.3.1 - 1 June 2015

* Dependency version ranges are now adapted smoothly (e.g. if a minor range is detected, the lower bound will be updated to the new version but setting the upper bound to the next higher minor version). The strategy can be switched to another one by defining the setting *dependency.range.change*.
* Invalid project locations are now displayed nicely.
* Version requests for projects that inherit its version from its parent are now ignored.
* Entire project paths can now be ignored (e.g. when using `projectRoot`).
* Fixed a bug in updateReferences command
* Added a `ensureVersion` command to assert a minimal required version tiger version.
* Command arguments in command line mode can now consume environment variables.

[Resolved issues in 1.3.1](https://github.com/inventage/version-tiger/issues?milestone=4&q=is%3Aclosed)

### 1.2.0 - 31 January 2014

* Introduced a `projectRoot` command in CLI and UI universe definition for adding projects recursively.
  You don't have to list all projects anymore. The following example will add all Maven projects
  recursively found inside the folder *workspace/projects*:<br/>
  `projectRoot workspace/projects`
* Now supporting POM version inheritance when updating references.
* Introduced support for plug-in based product files.
* Improved bundle manifest parser.
* Fixed preference page for setting default qualifiers.
* Improved initial project selection in _update version_ wizard.

[Resolved issues in 1.2.0](https://github.com/inventage/version-tiger/issues?milestone=3&state=closed)

### 1.1.0 - 22 January 2013

Initial public release
