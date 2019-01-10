# Aruba OS/Instant useful commands and techniques list

## Certificate management

### Guest portal and Web UI certificates management

Generating new key for Root CA:  
`openssl genrsa -out <Path to CA *.key file> 2048`  

Generating pair of key and cert for Root CA:  
`openssl req -x509 -new -key <Path to CA *.key file> -days <Valid period in days> -out <Path to CA certificate *.crt file>`  

Generating new key for resource cert:  
`openssl genrsa -out <Path to Resource *.key file> 2048`  

Generating request for the cert for resource:  
`openssl req -new -key <Path to Resource *.key file> -out <Path to Resource certificate request *.csr file>`  

Generating the cert from the request and signing it with Root CA cert:  
`openssl x509 -req -in <Path to Resource certificate request *.csr file> -CA <Path to CA certificate *.crt file> -CAkey <Path to CA *.key file> -CAcreateserial -out <Path to Resource certificate *.crt file> -days <Valid period in days>`  

Gluing the chain from resource private key, resource public cert and Root public cert:  
`type "<path to resource key file>.key" "<path to resource cert file>.crt" "<path to ca cert file>.crt" > "<path to result cert file>.crt"`  

!!! All paths for Win OS MUST be specified with backslashes !!!  

**Sources:** [community.arubanetworks.com](https://community.arubanetworks.com/t5/Controller-Based-WLANs/ArubaOS-Default-Certificate-Revocation-FAQ-Controllers/ta-p/275809), [community.arubanetworks.com](https://community.arubanetworks.com/t5/Controller-less-WLANs/ArubaOS-Default-Certificate-Revocation-FAQ-Instant/ta-p/275814), [community.arubanetworks.com](https://community.arubanetworks.com/t5/Controller-less-WLANs/Certificate-chain-hierarchy-recommended-for-Instant-AP/ta-p/292008), [community.arubanetworks.com](https://community.arubanetworks.com/t5/Controller-Based-WLANs/Generate-self-signed-certificate-with-OpenSSL/ta-p/275357), [community.arubanetworks.com](https://community.arubanetworks.com/t5/Controller-less-WLANs/How-to-Create-a-Certificate-for-Instant-Captive-Portal-using/tac-p/293773/highlight/true), [habr.com](https://habr.com/post/192446/)

***
