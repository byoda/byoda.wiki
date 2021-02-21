Owner|CA|CommonName|Signed By CA|Signs CSRs of|CSR Validation
----|----|----|----|----|-----
network|network root CA|root-ca.[network]|(self)|Account Issuing CA, Service Issuing CA|(N/A)
network|Account Issuing CA|accounts-ca.[network]|network root CA|account certs|account_id is UUID4 and unique
network|Service Issuing CA|service-ca.[network]|network root CA|service certs|service_id within range and unique
service|Service [service] Issuing CA|ca-[service_id].services.[network]|Service Issuing CA|Service cert, Service Membership Issuing CA|(N/A)
service|Service [service] Membership Issuing CA|members-ca-[service_id].services.[network]|Service [service] Issuing CA|membership cert|Membership_id is an UUID4 and unique
service|(N/A)|[service-id].services.[network]|Service [service] Issuing CA|(N/A)|(N/A)
account|(N/A)|[account_id].accounts.[network]|Account Issuing CA|(N/A)|(N/A)
account|(N/A)|[membership_id]_[service_id].members.[network]|Service [service] Membership Issuing CA|(N/A)|(N/A)

Each BYODA network operates a distributed CA infrastructure with certificates following [IETF RFC 5280](https://tools.ietf.org/rfc/rfc5280.txt). 
This RFC defines in Appendix A the CommonName field as an UTF-8 string of no more than 64 bytes. 
BYODA uses RSA keys of 3072 bits or longer for CAs and signs CSRs with SHA256. Accounts and services use RSA keys of 2048 bits or longer

The private keys of the 'network root CA' and the 'Service [service] Issuing CA' should be stored securely, preferably off-line & air-gapped.

The webserver receiving requests in the data pod also uses a signed TLS certificate. This is described in the Transport Security page
