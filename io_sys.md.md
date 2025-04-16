# IO.SYS

IO.SYS is formed by concatenating two binaries, compiled separately as MSLOAD.COM and MSBIO.BIN. The source code is in v4.0/src/BIOS.

The [system boot record](system_boot_record.md) loads the first three sectors of IO.SYS to 0070:0000 and jumps to it, with the registers set as follows:

* DL = INT 13 drive number we booted from.
* CH = media descriptor byte.
* AX:BX = First data sector on disk. If the BIOS Parameter Block does not have the extended signature, only BX is used.
* DS:SI = Original disk parameter table from ROM (vector 0x13)

## MSLOAD.COM

MSLOAD.COM is built from v4.0/src/BIOS/MSLOAD.ASM.

MSLOAD.COM copies the relevant parameters from the BIOS Parameter Block (BPB). It then copies itself to the end of main memory, leaving enough for one sector to read the FAT, and jumps to the copy. It then reads the rest of IO.SYS, copies the part that comes from MSBIO.BIN to 0070:0000, and jumps to that address.

IO.SYS has to start at cluster 2 (that is, the start of the data area) and the first three sectors have to be contiguous. This is a problem for creating a bootable disk under Linux, because the FAT file system driver starts the first file at cluster 3.

The calculation to determine whether the volume is FAT12 or FAT16 assumes 512 byte sectors and two FATs, regardless of what's in the BPB.

## MSBIO.BIN

MSBIO.BIN is built from these sources in v4.0/src/BOOT:

* MSBIO1.ASM
* MSCON.ASM
* MSAUX.ASM
* MSLPT.ASM
* MSCLOCK.ASM
* MSDISK.ASM
* MSBIO2.ASM
* MSHARD.ASM
* MSINIT.ASM
* SYSINIT1.ASM
* SYSCONF.ASM
* SYSINIT2.ASM
* SYSIMES.ASM

TBD