## Format
Our backup files are saved in an archive file, which is a with a *.zip* extension. These backup files are saved in *backups/* folder and their names are `yyyy-MM-dd-HH-mm` and the names should **not** be changed because they are also used for handling old backup deleting and other server actions.

## Archive's contents
### config/ folder
In the *config/* folder the SimpleServer configuration files are stored. Those files are all the files that are usually stored in the *simpleserver/* folder and this folder also contains the *simpleserver.properties* file.

## Restoring to an older backup
1. Stop the server before restoring.
1. Extract the archive file that you will be restoring to.
1. Move the contents of *config/* folder to *simpleserver/* folder.
  * *simpleserver.properties* needs to be moved to the folder in which the SimpleServer.jar is in instead.
1. Move all the other files and folders just the way they are to the *world/* folder.

We plan to include a new `/rollback` command allowing you to easily let SimpleServer take care of restoring all files to the state of a specified backup.
