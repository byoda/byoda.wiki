Welcome to the BYODA wiki! BYODA stands for Bring Your Own Data and Algorithms and intends to redesign the technical implementation of social media services.

For more information on the goals, read the [manifest](https://github.com/StevenHessing/byoda/wiki/BYODA-manifest)

Review the [architecture](https://github.com/StevenHessing/byoda/wiki/Architecture) to understand what all the various bits are and how they work together

Security is paramount for the protection of your data. As it is a big subject, the information is covered in several pages:
* [PKI setup](https://github.com/StevenHessing/byoda/wiki/PKI-CA-hierarchy) for authorization and authentication
* [Data transport](https://github.com/StevenHessing/byoda/wiki/Data-transport-security-and-privacy) security
* Encryption for [data storage](https://github.com/StevenHessing/byoda/wiki/Encrypted-data-storage-at-rest)
* [Data access](https://github.com/StevenHessing/byoda/wiki/Data-security) control

Social media services consists of members and their data. Byoda services each specify their own data models and the access they will have to the data stored according to that model in the data pods. JSON-LD will be used to describe the data model of a service, augmented with constructs to describe the access restrictions for that data.
