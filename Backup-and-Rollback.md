## Format
The backup files are saved in an archive file, which is a with a `.zip` extension. These backup files are saved in the `backups/` folder and their names in `yyyy-MM-dd-HH-mm.zip` format.
The names should **not** be changed because they are also used for handling old backup deleting and other server actions.

## Archive Contents
### 'config/' folder
This is where the SimpleServer configuration files are stored. These files are all the files that are usually stored in the `simpleserver/` folder. This folder also contains the `simpleserver.properties` file.

## Restoring to an older backup
1. Stop the server before restoring or a minecraft map loading error will occur corrupting the files.
1. Extract the archive file that you want restored.
1. Move the contents of `config/` folder to `simpleserver/` folder.
  *`simpleserver.properties` NEEDS to be moved to the folder in which the SimpleServer.jar is in.*
1. Move all the other files and folders, just the way they are, into your world folder (Default: `worlds/`).

We plan to include a new `/rollback` command allowing you to easily let SimpleServer take care of restoring all files to the state of a specified backup.
