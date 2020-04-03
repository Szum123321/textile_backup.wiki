# Textile Backup is highly configurable. Here you can find description of its config file.

***

> __Please, keep in mind, that not all features are available in every mod version!__

* ## BackupInterval
    * default: 3600
    * Here you can set the time in seconds between each automatic backup

* ## doBackupsOnEmptyServer
    * default: false
    * This setting allows you to specify whether backups should be done while there are no player on server. 

* ## shutdownBackup: (default: true)
    * default: true
    * This setting allows you to specify whether backup should be be made when server shuts down.

* ## path
    * default: "backup/"
    * Path to folder where backup files will be saved. Can be both absolute and relative to game folder. Deafultly is set to relative path to game folder (.minecraft/backup/)

* ## fileBlacklist __Not implemented yet! This feature will be available in next release!__
   * default: []
   * Here you can exclude files form being backuped. 

* ## perWorldBackup
   * default: false
   * Useful on singleplayer when you play on multiple worlds and want to have separate backups for each world.
     If set to true, inside backup [path](#path) additional folders will be created for each world.

