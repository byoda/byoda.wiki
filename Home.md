Welcome to the BYODA wiki! BYODA stands for _**Bring Your Own Data and Algorithms**_ and intends to redesign how social media services are implemented. The redesign should make _**people**_ the customers of these services instead of being the product that the service sells to advertisers. For more information on the goals, read the [manifest](https://github.com/StevenHessing/byoda/wiki/BYODA-manifest)

Byoda is committed to be open and transparent. The reference implementation will be open-source and leverage [open standards](https://github.com/StevenHessing/byoda/wiki/Standards). The APIs of the network are documented so that anyone can implement them. 

Review the [architecture](https://github.com/StevenHessing/byoda/wiki/Architecture) to understand what all the various bits are and how they work together. While the project will host the byoda.net network, anyone can start their own network and anybody can launch a service on the byoda.net network (subject to certain terms and conditions to prevent abuse, illegal activity etc). Similarly, a reference implementation of the data pod will be provided but anyone can either create their own data pod implementation, extend the reference implementation or implement the functionality in their existing personal cloud solution.

Security is paramount for the protection of your data. As it is a big subject, the information is covered in several pages:
* [PKI setup](https://github.com/StevenHessing/byoda/wiki/PKI-CA-hierarchy) for authorization and authentication
* [Data transport](https://github.com/StevenHessing/byoda/wiki/Data-transport-security-and-privacy) security
* Encryption for [data storage](https://github.com/StevenHessing/byoda/wiki/Encrypted-data-storage-at-rest)
* [Data access](https://github.com/StevenHessing/byoda/wiki/Data-security) control

Social media services consists of members and [their data](https://github.com/StevenHessing/byoda/wiki/Data). Services each specify their own data model and specifywhat access they will have to the data stored according to that model in the data pods. Each service will document their data model and access restrictions in a data contract. People can review the data contract of a service and based on that decide whether they want to become a member of the service or not. The data pod will then enforce that data contract on any request for the data it stores.
