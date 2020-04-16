# [Tribal Knowledge](https://www.isixsigma.com/dictionary/tribal-knowledge/)
- Use JAVA 8 for project SDK, in environment when running mvn etc.

# Guide

This is a guide to setting up a development environment for Maestro. 
It is one way of importing the project, but it is **NOT** the only way.
The importing It is based on IntelliJ IDEA (v. 2018.3.5 as of writing)
Typically, it is a good idea to build it with Maven before importing: `alias mvni="mvn install -Dmaven.test.skip=true -Dmaven.javadoc.skip=true"`
The step will be presented in a list followed by figures for each step.

1. Clone Maestro/download zip/...
2. IntelliJ: _Import Project_ using the directory _maestro_
3. IntelliJ: Select _Import project from external model_ and choose _Maven_
4. IntelliJ: **Untick** search for projects recursive and **Untick** import Maven Project automatically
5. IntelliJ - Select profiles: Tick _default_
6. IntelliJ - Select Maven projects to import: Tick **ONLY** _org.intocps:root:x.x.xx-SNAPSHOT_
7. IntelliJ - Please select project SDK: JDK 1.8.xxx
8. IntelliJ - Project name and location: xx
9. IntelliJ: Install Scala plugin (Preferences -> Plugins -> Scala)
10. Intellij: Go to File -> Project Structure -> Global Libraries -> Add scala-SDK to coe module
[[figures/intellij-import/import_project0.png]]
[[figures/intellij-import/import_project1.png]]
[[figures/intellij-import/import_project2.png]]
[[figures/intellij-import/import_project3.png]]
[[figures/intellij-import/import_project4.png]]
[[figures/intellij-import/import_project5.png]]
[[figures/intellij-import/import_project6.png]]