# MS-DOS 4.0, buildable and installable

This repository forks from the Microsoft MS-DOS release to make MS-DOS 4.0 buildable and to produce installable floppy images.

## Installation notes

At this writing, the 360 KB floppy images don't install.

For the others, boot from the "install" image. You will be prompted to insert a blank disk; a new, empty image of the same size as the install medium will do.

For the 1.2M and 1.44M images, the "install" and "operating" disks are the same. Just press ENTER when prompted for the "operating" disk.

## Detailed description

* [Master boot record](master_boot_record.md)
* [System boot record](system_boot_record.md)
* [IO.SYS](io_sys.md)
* [MSDOS.SYS](msdos_sys.md)
* [COMMAND.COM](command_com.md)