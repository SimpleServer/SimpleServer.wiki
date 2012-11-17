***Attention Bukkit users:*** Make sure you set up Bukkit to work with SimpleServer (world-container)! See the installation section at the [[Bukkit]] page.

## Backup
SimpleServer has a backup system that enables you to save the server´s map and configuration.
Backups are saved to ZIP-archives which can be found in the `backups/` directory.
Backups can be initiated automatically or by users with enough permissions for the command.

### Auto-backups
By default, SimpleServer initiates an automatic backup every 30 minutes.
This behaviour can be changed in the configuration files, see [[Options Summary]].
Automatic backups are stored in the `backups/auto/` directory and are named in a `yyyy-MM-dd-HH-mm.zip` format.
The names should *not* be changed because they are also used for handling old backup deleting and other server actions.

### Manual backups
If you want to initiate a backup manually, you can use the `backup` command:
- `backup` to create a default backup, the same way like auto-backups
- `backup <tag>` to create a backup that is named *tag* and stored in the `backups/tagged` directory.

### Archive Contents
A list of all files and directories that are included in the backup
(starting in the server´s main directory, i.e., where the `simpleserver.jar` file is):
```
FILE/DIRCETORY               --> BACKUP ARCHIVE

<levelName>/                 --> ./map/
simpleserver/                --> ./config/
simpleserver.properties      --> ./config/:if expand("%") == ""|browse confirm w|else|confirm w|endif
 
```
### 'backup.info' file
This file includes the following information about the backup:
- Version of the backup system (how the archive is structured)
- Information if Bukkit was used (archive content is different)
- Backup date

## Rollback
*Warning:* The rollback feature is still experimental and should be used with care.
If the rollback fails or is incorrect, you may have to restore the server manually (see section below).

With the `rollback` command, the server status can be set back to a status of a previously made backup.

**Syntax:** `rollback [force] [tag|@n]`

- `force` Do the rollback even if there are warnings, for example because the integrity check failed
- `tag` Rollback to the backup named *tag*
- `@n` Rollback to the n-th last auto backup

### Integrity check
Before executing the rollback, SimpleServer checks for integrity using the `backup.info` file.
If the current backup system version is different from the one with which the backup was created or
bukkit was used before and isn´t now (or the other way round) SimpleServer won´t do the rollback
and show a warning. To reset the status anyway, you may have to do the rollback manually.
If you are really sure that the rollback command would function anyway,
you can force it with the `force` option.

## Known problems

### The status after rollback is not the same as the one from the backup
When doing two backups right one after the other you do not get the same (smiliar) statuses when you roll back to them.
The second backup seems to be the correct status, the first seems older.
The reason for this behavior is not clear.

**Workaround:** Creating two backups instead of one -- if you roll back to the second one, you will probably get the correct status.

## Manually restoring to an older backup
If a rollback us not applicable, not working or you want to reset manually, follow these steps:
1. Stop the server before restoring or a minecraft map loading error will occur corrupting the files.
1. Extract the archive file that you want restored.
1. Move the files and directories in `map/` and `config/` to the places they were taken from (see section "Archive Contents").
   Directories should be replaced completely (deleted first and then replaced by the one from the backup).

