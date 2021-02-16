Owner|CA|CommonName|Signed By CA|Signs CSRs of|CSR Validation
----|----|----|----|----|-----
network|network root CA|network-[network]|(self)|Account Issuing CA, Service Issuing CA|(N/A)
network|Account Issuing CA|network-[network]-accounts-issuing|network root CA|account certs|account_id is UUID4 and unique
network|Service Issuing CA|network-[network]-services-issuing|network root CA|service certs|service_id within range and unique
service|Service [service] Issuing CA|service-[service_id]-issuing|Service Issuing CA|Service cert, Service Membership Issuing CA|(N/A)
service|Service [service] Membership Issuing CA|service-[service_id]-member-issuing|Service [service] Issuing CA|membership cert|Membership_id is an UUID4 and unique
service|(N/A)|service-[service-id]|Service [service] Issuing CA|(N/A)|(N/A)
account|(N/A)|account-[account_id]|Account Issuing CA|(N/A)|(N/A)
account|(N/A)|member-[membership_id]|Service [service] Membership Issuing CA|(N/A)|(N/A)

Each BYODA network operates a distributed CA infrastructure with certificates following [IETF RFC 5280](https://tools.ietf.org/rfc/rfc5280.txt). 
This RFC defines in Appendix A the CommonName field as an UTF-8 string of no more than 64 bytes. This means that there are limitations for the length of some of the fields.
- The network label must not exceed 32 characters and consist of characters [a-zA-Z0-9-._~].
- The service label must not exceed 32 characters and consist of characters [a-zA-Z0-9-._~].
- The service_id must be a number between between POWER(2,32) AND POWER(2,64)-1 and is included in the CommonName in hexidecimal notation. Service IDs between 0 and POWER(2,32)-1 are reserved for future use. CSRs for service IDs with values equal or larger than POWER(2,64) or as UUIDs will be rejected.
- The account_id is an UUID4 in textual representation, ie. 'a16ab420-5c66-412a-a894-b21d6ae1210c'
- The membership_id is an UUID4 in textual representation and a person may chose to have this membership_id match their account_id after considering the privacy implications.
- UUID4s are defined in [IETF RFC 4122](https://tools.ietf.org/html/rfc4122)

BYODA uses RSA keys of 3072 bits and signs CSRs with SHA256.

The private keys of the 'network root CA' and the 'Service [service] Issuing CA' should be stored securely, preferably off-line & air-gapped.

The webserver receiving requests in the data pod also uses a signed TLS certificate. This is described in the Transport Security page
