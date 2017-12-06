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
**Attention!** All commands must be entered in **configuration mode**.  

Enabling Cisco Quiet Mode to prevent login attacks over HTTP, Telnet or SSH: `login block-for <XX> attempts <YY> within <ZZ>`.  
Where (_all values must be in range of **1-65535**_):  
* `<XX>` – time interval in seconds when device will being in quiet mode;
* `<YY>` – amount of failed authentication attempts;
* `<ZZ>` – time interval in seconds for which failed auth attempts will be counted.  

Adding the rule that allowing to connect to the device even it's in quiet mode:  
`ip access-list standard <Rule name>`  
`permit <IP network address> <Wildcard mask>`  

Also, for single host this rule can be written in next form: `permit host <Hostname or host's IP address>`.  
Where:  
* `<Rule name>` – name of the ACL rule (single word);  
* `<IP network address>` – IP address of the network (like `192.168.1.0`);  
* `<Wildcard mask>` – [wildcard mask](https://en.wikipedia.org/wiki/Wildcard_mask) (like `0.0.0.255` also known as equivalent of `255.255.255.0` network mask or `/24`);  
* `<Hostname or host's IP address>` – single word hostname or host IP address (like `admin-pc` or `192.168.1.13`).

Closing rule and saving changes: `exit`.

Assigning the ACL rule to the Quiet Mode politic: `login quiet-mode access-class <Rule name>`.  

Viewing current device status and Quiet Mode configuration: `show login`.  

**Source:** [ccie-or-null.net](https://ccie-or-null.net/tag/cisco-quiet-mode/)

***

## Viewing statistics

### Interfaces statuses and traffic rates

All interfaces statuses and traffic rates on them can be fetched in simple way using command:  
`show interfaces | include line_protocol | input_rate | output_rate`  

The `include` command performs template comparison on the output of the `show interfaces` command.  

**Source:** [slaptijack.com](https://slaptijack.com/networking/show-cisco-interface-status-and-traffic-rates-only/)

***

### Unsuccessful login attempts

All failed login attempts (including login name, IP address, port, attempts count and time of each event) can be shown using command: `show login failures`.

***

## Monitoring

### SNMP monitoring
**Attention!** All commands must be entered in **configuration mode**.  

Enabling SNMP server: `snmp-server community <Access password> <Access level> <Rule name>`.  
Where:  
* `<Access password>` – password (single word), which needed to access the SNMP server;
* `<Access level>` – accepting two values:
  * `RO` – read-only access;
  * `RW` – full access (read and write operations).
* `<Rule name>` – ACL rule name (optional), which regulates which hosts can connect to the SNMP server.

**Attention!** It's highly recommended to create an ACL rule for access limitation for a single host (e.g. monitoring server):  
`ip access-list standard <Rule name>`  
`permit <Hostname or host's IP address>`  

Where:   
* `<Hostname or host's IP address>` – single word hostname or host IP address (like `admin-pc` or `192.168.1.13`).

Closing rule and saving changes: `exit`.

**Attention!** It's highly recommended to create an denying ACL rule for the requests from **WAN**:  
`ip access-list extended <Rule name>`  
`deny udp any host <WAN interface IP address> eq snmp`  
`permit ip any any`  

And assign it to **WAN** interface:  
`interface FastEthernet <Interface number>`  
`ip access-group <Rule name> in`  

Now device's SNMP server can be accessed by the allowed host using password in read-only mode.

**Source:** [techrepublic.com](https://www.techrepublic.com/blog/data-center/configure-snmp-on-a-cisco-router-or-switch/)

***
