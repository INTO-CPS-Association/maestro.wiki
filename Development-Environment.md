This is a guide to setting up a development environment for Maestro.
It is based on IntelliJ IDEA (v. 2018.2.1 as of writing)

2. IntelliJ: _Import Project_ using the directory _maestro_ (cloned in step 1.)
3. IntelliJ: Select _Import project from external model_ and choose _Maven_
4. IntelliJ - Select profiles: Tick _default_
5. IntelliJ - Select Maven projects to import: Tick **ONLY** _org.intocps:root:x.x.xx-SNAPSHOT_
6. IntelliJ - Please select project SDK: JDK 1.8.xxx
7. IntelliJ - Project name and location: xx
8. IntelliJ: Install Scala plugin (Preferences -> Plugins -> Scala)
9. Intellij: Go to File -> Project Structure -> Global Libraries -> Add scala-SDK to coe module