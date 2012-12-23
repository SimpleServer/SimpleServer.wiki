## Dependencies
* [Java Development Kit](http://www.oracle.com/technetwork/java/javase/downloads/jdk-6u30-download-1377139.html) for Java 6 or newer
* [Apache Ant](http://ant.apache.org)

## Acquiring the source code
### Latest version
You can either clone the git repository directly:

    git clone git://github.com/SimpleServer/SimpleServer.git

Or download a tarball from the [downloads section](https://github.com/SimpleServer/SimpleServer/downloads).

### Older versions
To build an older SimpleServer version (commit) you can either do `git checkout <commit>` what brings the the files to the status of that commit (if you cloned the repository) or download a zip-archive from github:
In the commit list (register tab "Commits"), find the commit of which you want to get the source from. Then click "Browse code" and then on the little "ZIP" button (top left).

### Finding the commits for special protocol versions
- Browse the commit list and look for the content of the commit messages
- Browse the history of the `CHANGES` (change log file)
- Browse the [tag list](http://github.com/SimpleServer/SimpleServer/tags). We usually create a tag for each SimpleServer version. Here you can download the source directly.

## Building from command line
* Switch to the SimpleServer folder
* Execute  `ant`

If everything went fine the *SimpleServer.jar* should be inside the *release* folder.

## Building from Eclipse
* Right-click on *build.xml* and choose *Run As > Ant Build*