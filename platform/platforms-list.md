List, timeline mapping of platforms of interest by year,region + notes. Note that this is NOT a complete list, many mapping is missing, espacially for Japan. And some series are excluded because of no interest

America mapping based on OSS release:   
https://web.archive.org/web/20120717055235/https://products.sel.sony.com/opensource/source_tv.shtml   
Update file mentions from avsforum.com

Europe mapping based on bulletin TV_Keypartslist_v46.xls (listing all TV models released in 2007 and beyond [..]):   
http://televid-sib.org/index.php?PHPSESSID=vivda2fje0p3li7netsg1itlup&topic=131399.msg269962#msg269962

Japan mapping based on this useful chart website:   
https://avchart.g3.xrea.com/lctv/lctv07so.html   
And update releases:   
https://www.sony.jp/bravia/update/

## Platform types
There are three main types of the platforms of interest:
### [main] EMMA/Sony Linux
This type was first seen on SF1EG in 2004, and was used in Japanese TVs (and some US) until 2010, when this platform became the main global one (AZ1), since then it is used on all region TVs. Following, it was also used with non-EMMA Sony CPUs (AZ2-RB2). See files of respective platform for more info. The firmware files (.bin) are dfwrap encrypted container with FRZ/FRA inside.

### EMMA RTOS
Before 2010, this was the type used on most European models. It utilizes NEC EMMA series cpu, but runs a custom RTOS instead of Linux. This is described in more detail in `non-linux.md`. The firmware files used are SPF/SPF2.

### Xilleon Linux
Before 2010, this was the type used on most American models. It utilizes ATI/AMD Xilleon Series CPUs, with Linux. Not much is known about this platform yet. It uses .p08/.p09 firmware Package files, or .d05/.d06 for older.

### Others
Platforms out of scope include:
- MediaTek platform (see `mediatek.md`), with .pkg update files
- NXP platform (see `nxp.md`), with .upg update files
- Any bare metal boring non Linux non rtos stuff

# Platforms list

## 2004
### SP1 (America)
Based on ATI Xilleon 226

### SF1EG (Japan)
See `SF1EG`, for TVs with EE+GS  
Based on EMMA2HL   
Dumped

## 2005
### MIX5 (America)
Based on ATI Xilleon 226   
Firmware update file name(s): `sony_dtv_upgrade.d05`, `sony_mix_uc_upgrade.c05`.    
Downloads are lost to time.

## 2006
### FIX (America)
Based on ATI Xilleon X240H, NAND=16MB, 128KB NOR   
Firmware update file name(s): `sony_dtv_upgrade.d06`, `sony_dtv_data.s06`, `sony_chassis_download.sc06m`, `sony_dtv_data.u06`.     
Downloads are lost to time.

## 2007
### WAX3 (America)
Based on Xilleon X242, NAND=16MB, 128KB NOR

### FIX2 (America)
Based on EMMA2TH, NAND:2x64M=128M(?), 2Mbit NOR   
Firmware file name is like `sony_dtv/001F0101_00160000.bin`, same format as later TVs. Could be an interesting one, but sadly all downloads are lost to time.

### FL1 (America)
Used in XEL-1, based on Xilleon X242

### WAX3 (Europe)
Based on EMMA2LR, running RTOS (`non-linux.md`)

### FIX2 (Europe)
Based on EMMA2TH, running RTOS (`non-linux.md`)

### WAX3 (Japan)
Used in KDL-J3000/J5000, uses `BJ1` board with EMMA2TH, see `WAX3JP`   
Dumped

### FIX2(?) (Japan)
Used in KDL-V3000/V5000/W5000/X5050/X5000/X7000, it is most likely FIX2.

### FL1 (Japan)
Used in XEL-1, based on EMMA2TH

## 2008
### MA2/F (America)
Based on Xilleon X244

### EX1/EZ1 (America)
Ex. XBR6,XBR7 series   
Based on Xilleon X245, OneNAND 64MB, RAM DDR2 64MB   
Firmware file is `sony_dtv_packageXXXX.p08`, the format is as in `tool/sony_pkg.py`(big endian), main data is encrypted.

### EG1L/EG1H/EG1W (Europe)
Based on EMMA3SL, running RTOS (`non-linux.md`)

### FL1E (Europe)
Used in XEL-1, based on EMMA3SL, running RTOS (`non-linux.md`)

### Unnamed1 (Japan)
No known name, used in KDL-M1/J1/JE1/F1/V1, with `BJ1` board (yes, seemingly its board has the SAME marking as WAX3JP board. But it's not the same). NAND=2x32MB(k9f5608u0d)=64MB

### Unnamed2 (Japan)
No known name, used in KDL-W1

### Unnamed3 (Japan)
No known name, used in KDL-XR1/X1

### Unnamed4 (Japan)
No known name, used in KDL-40XZ1

## 2009
### EX2R (America)
Based on Xilleon X243   
Firmware file is basic on ATI update format, not encrypted, not very interesting.

### EX2M (America)
Ex. XBR9(except 32) series  
Based on Xilleon X255   
See `EX2M`

### EX2L (Europe)
Based on EMMA3TL, running RTOS (`non-linux.md`), SPF2 firmware

### Unnamed1 (Japan)
No known name, used in KDL-V5/J5, with `BJE` board. NAND 1x64MB(k9f1208u0c)=64MB

### Unnamed2 (Japan)
No known name, used in KDL-W5/F5, with `BJW` board. NAND 2x64MB(k9f1208u0c)=128MB. Possibly based on EMMA3TH

### Unnamed3 (Japan)
No known name, used in KDL-ZX5

### EX2H (Brazil)
Based on EMMA3TH

## 2010
### AZ1 (Global)
(AZ1L/AZ1H/AZ1BD)   
Based on EMMA3TL2/EMMA3TH   
See `AZ1`  
Dumped

### BT1 (America?)
for Google TV,android running on Intel Atom CE board, main TV board uses same hardware as AZ1 (EMMA3TL2).

## 2011
### AZ2 (Global)
(AZ2F)   
Based on Atreyu  
See `AZ2`  

## 2012
### AZ3 (Global)
(AZ3F/AZ3SR)   
Based on Atryeu   
See `AZ3`  
Including AZ3SR, which was used on the 84X9000 series TV.

## 2013
### RB1 (Global)
(RB1G/RB1FS)   
Based on Ayu2   
See `RB1`  
Dumped and rooted

## 2014
### RB2 (Global)
(RB2G/RB2T)   
Based on Ayu2   
See `RB2`  
Dumped and rooted
