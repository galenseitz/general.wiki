# Problem
Seagate firmware tool dl_sea_fw does not work with CentOS 7 (and probably most modern distros).
This article describes how to do a firmware update of a Seagate harddisk using linux. Successfully tested with an with 2TB Seagate Barracuda 7200.14 (AF) ST2000DM001-1CH164 disk.


***
**Important: following the steps described here can easily brick your harddisk and/or lead to other serious problems with your computer. Make sure your fully understand every step. Especially the extraction of the firmware may differ. Do a backup of all your data before you start. Double check your backup. I am not responsible for any damage occuring by following this description.**
***

# Steps to perform
Ok, you have been warned. But i successfully updated my firmware as follows:
  * make backup of all your data
  * obtain firmware update from Seagate website (in my case: SeagateFirmwareUpdate.Barracuda-GrenadaBP-CC29-CC49.sg-SFX)
  * extract firmware LOD files (see combination of awk and tail command below)
  * update disk with linux hdparm tool

# Detail transcript of sample update session

    $ sudo smartctl -i /dev/sdf
	smartctl 6.2 2013-07-26 r3841 [x86_64-linux-4.3.0usbcon.jd.x86_64] (local build)
	Copyright (C) 2002-13, Bruce Allen, Christian Franke, www.smartmontools.org  
        
	=== START OF INFORMATION SECTION ===
	Model Family:     Seagate Barracuda 7200.14 (AF)
	Device Model:     ST2000DM001-1CH164
	Serial Number:    XXXXXXXX
	LU WWN Device Id: X XXXXXX XXXXXXXX
	Firmware Version: CC26
	User Capacity:    2,000,398,934,016 bytes [2.00 TB]
	Sector Sizes:     512 bytes logical, 4096 bytes physical
	Rotation Rate:    7200 rpm
	Device is:        In smartctl database [for details use: -P show]
	ATA Version is:   ATA8-ACS T13/1699-D revision 4
	SATA Version is:  SATA 3.0, 6.0 Gb/s (current: 6.0 Gb/s)
	Local Time is:    Sat Dec  5 19:39:35 2015 CET
        
	==> WARNING: A firmware update for this drive may be available,
	see the following Seagate web pages:
	http://knowledge.seagate.com/articles/en_US/FAQ/207931en
	http://knowledge.seagate.com/articles/en_US/FAQ/223651en

	SMART support is: Available - device has SMART capability.
	SMART support is: Enabled
	$ awk '/^__ARCHIVE_BELOW__/ {print NR + 1; exit 0;}' SeagateFirmwareUpdate.Barracuda-GrenadaBP-CC29-CC49.sg-SFX
	82
	$ tail -n+82 SeagateFirmwareUpdate.Barracuda-GrenadaBP-CC29-CC49.sg-SFX |tar xvfz -
	$ ls *.LOD
	GBP1TBCC49.LOD  GBP2TBCC29.LOD  GBP3TBCC29.LOD
	$ sudo hdparm --yes-i-know-what-i-am-doing --please-destroy-my-drive --fwdownload GBP2TBCC29.LOD /dev/sdf
	........ Done.
	$ sudo smartctl -i /dev/sdf
	...
	Firmware Version: CC29
	User Capacity:    2,000,398,934,016 bytes [2.00 TB]
	Sector Sizes:     512 bytes logical, 4096 bytes physical
	Rotation Rate:    7200 rpm
	Device is:        In smartctl database [for details use: -P show]
	ATA Version is:   ACS-2, ACS-3 T13/2161-D revision 3b
	SATA Version is:  SATA 3.1, 6.0 Gb/s (current: 6.0 Gb/s)
	Local Time is:    Sat Dec  5 20:01:07 2015 CET
	...
