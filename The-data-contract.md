The data contract is pivotal in the BYODA architecture. Each service defines its data contract. It specifies what data the service can store in the data pod and what data it can retrieve. The service digitally signs the data contract. When someone joins a service, they have to agree to the data contract offered by the service. After acceptance of the data contract, the data pod validates for each data request whether the data request is allowed per the data contract.

The data contract defines a namespace in which the data for the service will be stored and retrieved. The data contract will support a number of data types that can be used in the contract, such as strings, integers, lists, objects, counters, gauges, messages, posts, videos, images, etc., etc. 

The data contract will specify data access for three different categories:
|actor|access|examples|
|----|----|----|
|Service|read/write|a post, a video, a like, a relationship with other entities|
|Member|read/write|a message, a like, a relationship with other entities|
|Service|read-only|specific data from the namespaces of other services|

For the third category, accepting this part of the data contract is optional and the person joining the service will explicitly have to approve the data access for each of the namespaces of the other services.

A service can introduce a newer version of the data contract. An existing member of the service has to explicitly accept the new data contract for it to become in effect. A service must continue to support previous versions of the data contract up to a to be determined period of time after introducing a new version of the data contract but does not have to support new features introduced with the new version of the data contract. A new data contract must offer backward support for older versions of the data contract. That will typically mean that existing fields should not be changed or deleted.

The data contract is specified using [JSON Schema](https://json-schema.org/) with additional annotations to specify the access controls for each data element and for the digital signature of the data contract. The data pod will not have specific functionality for a service. A Graph API is exposed to allow services and other members to submit queries matching the data model generated from the data contract.