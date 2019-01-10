# Aruba OS/Instant useful commands and techniques list

## Guest portal and Web UI certificates management

### Generating self-signed certificate with OpenSSL

Generating new key for the Root CA:  
`openssl genrsa -out <Path to CA *.key file> 2048`.  

Generating pair of key and cert for Root CA:  
`openssl req -x509 -new -key <Path to CA *.key file> -days <Valid period in days> -out <Path to CA certificate *.crt file>`.  

Generating new key for teh Resource cert:  
`openssl genrsa -out <Path to Resource *.key file> 2048`.  

Generating request for the cert for the Resource:  
`openssl req -new -key <Path to Resource *.key file> -out <Path to Resource certificate request *.csr file>`.  

Generating the cert from the request and signing it with Root CA cert:  
`openssl x509 -req -in <Path to Resource certificate request *.csr file> -CA <Path to CA certificate *.crt file> -CAkey <Path to CA *.key file> -CAcreateserial -out <Path to Resource certificate *.crt file> -days <Valid period in days>`.  

**Note:** Self-signed certificates will be untrusted by devices due unknown certificate issuer (devices will get _**SEC_ERROR_UNKNOWN_ISSUER**_ error in browser)! For resolving this issue you must use public certificate, validated by trusted public CA server (like Comodo, Verisign, Let's Encrypt, etc.). Public certificate can be on any FQDN name (Controller will use specified in certificate value).  

**Sources:** [community.arubanetworks.com](https://community.arubanetworks.com/t5/Controller-Based-WLANs/ArubaOS-Default-Certificate-Revocation-FAQ-Controllers/ta-p/275809), [community.arubanetworks.com](https://community.arubanetworks.com/t5/Controller-less-WLANs/ArubaOS-Default-Certificate-Revocation-FAQ-Instant/ta-p/275814), [community.arubanetworks.com](https://community.arubanetworks.com/t5/Controller-Based-WLANs/Generate-self-signed-certificate-with-OpenSSL/ta-p/275357), [community.arubanetworks.com](https://community.arubanetworks.com/t5/Controller-less-WLANs/How-to-Create-a-Certificate-for-Instant-Captive-Portal-using/tac-p/293773/highlight/true), [habr.com](https://habr.com/post/192446/)

***

### Generating certificate ready for uploading to Aruba Controller/Instant AP

Gluing the target file from Resource private key, Resource public cert and Root public cert:  
* **Windows OS:**  
`type "<Path to Resource *.key file>" "<Path to Resource certificate *.crt file>" "<Path to CA certificate *.crt file>" > "<Path to the Resource combined file in *.crt format>"`;  
**Note:** All paths for must be specified with backslashes!  
* **Linux OS:**  
`cat <Path to Resource *.key file> <Path to Resource certificate *.crt file> <Path to CA certificate *.crt file> > <Path to the Resource combined file in *.crt format>`.  

**Source:** [community.arubanetworks.com](https://community.arubanetworks.com/t5/Controller-less-WLANs/Certificate-chain-hierarchy-recommended-for-Instant-AP/ta-p/292008)

***

### Uploading certificate for Captive portal to Instant AP

For uploading certificate you must execute this command from Instant controller via console:  
`copy tftp <TFTP Server IP address> <Certificate filename> cpserver cert <Certificate password (can be blank)> format <Certificate format (pem or crt)>`.

Or you can use Web UI for the upload starting from version **6.5.2**.

**Source:** [arubanetworks.com](https://www.arubanetworks.com/techdocs/Instant_421_WebHelp/Content/UG_files/Authentication/Certificates.htm)

***
