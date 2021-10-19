## Commands to initialize and view the flash file system
* flash_init (initializes the flash file system)
* dir flash: (shows content of the ffs)
## Commands to delete the switch configuration file and VLAN database
* del flash:config.text
* del fhasl:vlan.dat
## Commands to rename the switch configuration file
From recovery mode:
* flash_init
* rename flash:config.text flash:[new name]
* boot
## How to reset an unknown password on a switch
To overwrite existing secret password:
* enable secret [password]
To overwrite existing console password
* line con 0
* password [password]