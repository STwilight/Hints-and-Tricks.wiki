# Cisco router useful commands list

## Configuration management

### Configuration Backup and Restore using TFTP server
Copying the running configuration file to the TFTP server: `copy running-config tftp`  
Next credentials will be requested:  
> Address or name of remote host []? _\<IP address or DNS name\>_  
> Destination filename []? _\<File name\>_

**Source:** [cisco.com](https://www.cisco.com/c/en/us/support/docs/ios-nx-os-software/ios-software-releases-122-mainline/46741-backup-config.html#tftp)

***

## Security Enhancement

### Enabling Cisco Quiet Mode
Enabling Cisco Quiet Mode to prevent login attacks over HTTP, Telnet or SSH: `login block-for XX attempts YY within ZZ`  
Where (_all values must be in range of **1-65535**_):  
* _XX_ – time interval in seconds when device will being in quiet mode;
* _YY_ – amount of failed authentication attempts;
* _ZZ_ – time interval in seconds for which failed auth attempts will be counted.  

**Attention!** Command must be entered in **configuration mode**.