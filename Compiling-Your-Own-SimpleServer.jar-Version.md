## Dependencies
* [Java Development Kit](http://www.oracle.com/technetwork/java/javase/downloads/jdk-6u30-download-1377139.html) for Java 6 or newer
* [Apache Ant](http://ant.apache.org)

## Acquiring the source code
You can either clone the git repository directly:

    git clone git://github.com/SimpleServer/SimpleServer.git

Or download a tarball from the [downloads section](https://github.com/SimpleServer/SimpleServer/downloads).

To build an older SimpleServer version (commit) you can either do `git checkout <commit>` what brings the the files to the status of that commit (if you cloned the repository) or download a zip-archive from github:
In the commit list (register tab "Commits"), find the commit of which you want to get the source from. Then click "Browse code" and then on the little "ZIP" button (top left).

## Building from command line
* Switch to the SimpleServer folder
* Execute  `ant`

If everything went fine the *SimpleServer.jar* should be inside the *release* folder.

## Building from Eclipse
* Right-click on *build.xml* and choose *Run As > Ant Build*