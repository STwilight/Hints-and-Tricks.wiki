# Windows systems useful commands list

## Activation and Licensing

### Manual Windows system activation

To enter new/change existing Windows product key use `slui 3` command.  
To activate Windows using phone execute `slui 4` command.  

To uninstall current product key and set trial state use: `slmgr /upk`.  
To remove product key from the registry run: `slmgr /cpky`.  
To reset product key and start an evaluation period: `slmgr /rearm`.  

**Note:** all `slmgr` commands must be executed with elevated privileges. 

**Sources:** [urtech.ca](https://www.urtech.ca/2016/02/solved-how-to-activate-windows-10-server-2016-through-command-line/), [ss64.com](https://ss64.com/nt/slmgr.html)

***

### Windows system activation using deployed KMS server

For OS activation using on-premise deployed KMS server you need to execute several commands on client machine.  
**Note:** all commands must be executed with elevated privileges.  

Installing the KMS key for your Windows product ([see full list of keys there](https://docs.microsoft.com/en-us/windows-server/get-started/kmsclientkeys#windows-server-semi-annual-channel-versions)):  
`slmgr /ipk XXXXX-XXXXX-XXXXX-XXXXX-XXXXX`.  

Specifying the address of the KMS server manually (in case if you have no locally installed DNS server):  
`slmgr /skms <KMS Server FQDN or IP address>:1688`.  

Activating Windows on KMS server:  
`slmgr /ato`.  

Checking Windows activation status:  
`slmgr /dli`.  

**Sources:** [docs.microsoft.com](https://docs.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-R2-and-2012/dn502531(v=ws.11)), [docs.microsoft.com](https://docs.microsoft.com/en-us/windows-server/get-started/kmsclientkeys), [theitbros.com](https://theitbros.com/activate-windows-with-kms-server/)

***

### Office package activation using deployed KMS server

**Source:** [docs.microsoft.com](https://docs.microsoft.com/en-us/deployoffice/vlactivation/tools-to-manage-volume-activation-of-office)

***

## Maintenance

### Windows Defender disabling

To disbale Windows Defender you must change policy settings.  
For this push `Win + R` key combination and run `gpedit.msc` (Local Group Policy Editor).  
Then navigate next path:  
> Computer Configuration > Administrative Templates > Windows Components > Windows Defender Antivirus

Then find policy named `Turn off Windows Defender Antivirus` and set it's value to `True`, then reboot.

**Source:** [windowscentral.com](https://www.windowscentral.com/how-permanently-disable-windows-defender-windows-10)

***