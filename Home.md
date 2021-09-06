Welcome to the BYODA wiki! BYODA stands for _**Bring Your Own Data and Algorithms**_ and intends to redesign how social media services are implemented. Byoda is a radical new social media platform:
- Your data is stored on your own data pod. You fully control access to your data. 
- You can select the algorithms used to generate your feed
- Everyone can deliver apps and services on the social media platform.
- The platform software is open source.

The redesign should make _**people**_ the customers of these services instead of being the product that the service sells to advertisers. For more information on the goals, read the [manifest](https://github.com/StevenHessing/byoda/wiki/BYODA-manifest).

There are three mailing lists for this project:
* [Announcements for the Byoda project](https://groups.io/g/takebackyourdata-announce)
* [Discussions about the Byoda project](https://groups.io/g/takebackyourdata-discuss)
* [Discussions between developers of Byoda components](https://groups.io/g/takebackyourdata-dev)

Review the [architecture](https://github.com/StevenHessing/byoda/wiki/Architecture) to understand what all the various bits are and how they work together. 

Byoda is committed to be open and transparent. The reference implementation will be open-source and leverage open standards. The APIs of the network are documented so that anyone can implement them. The project will:
* Deliver reference implementations for the directory server, the pod and a service
* Host the 'byoda.net' network and the services 'default' and 'addressbook' and will operate these on a non-profit basis

Everyone will be able to:
* start their own network 
* launch a service on the byoda.net network (subject to certain terms and conditions to prevent abuse, illegal activity and the like).
* modify the reference implementation of the pod, create their own implementation of the pod or embed the functionality in their existing personal cloud solution

Security is paramount for the protection of the data in your pod. As it is a big subject, the information is covered in several pages:
* [PKI setup](https://github.com/StevenHessing/byoda/wiki/PKI-CA-hierarchy) for authorization and authentication
* [Data transport](https://github.com/StevenHessing/byoda/wiki/Data-transport-security-and-privacy) security
* Encryption for [data storage](https://github.com/StevenHessing/byoda/wiki/Encrypted-data-storage-at-rest)
* [Data access](https://github.com/StevenHessing/byoda/wiki/Data-security) control

Social media services consists of members and [their data](https://github.com/StevenHessing/byoda/wiki/Data). Services each specify their own data model and specify what access they will have to the data stored according to that model in the data pods. Each service will document their data model and access restrictions in a data contract. People can review the data contract of a service and based on that decide whether they want to become a member of the service or not. The data pod will then enforce that data contract on any request for the data it stores.
