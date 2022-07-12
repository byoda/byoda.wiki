Services define in their data contracts what data they store in your data pod and what data they collect centrally. The definition of the data uses the [JSON-Schema](https://json-schema.org/) format. The JSON-Schema format is enriched with data access controls, allowing your pod to provide a __data firewall__.
## Data categories
Data can be roughly categorized into 4 groups:
- Profile data: your account identifier, your first name, your nickname, your address etc. Note that you are able to specify different values for profile data for different services so you can have 'alternate' profiles
- Network data: your relations with other persons or 'assets', such a videos, posts, pictures etc. Relations can be things like 'like', 'watched', 'is_family_member', 'is_colleague_of', 'is_friend_of' etc.
- Content data: videos, messages, posts, pictures, etc. While services may store content on their own infrastructure, access to this content must be enforced as specified in the data contract. When services store content on their own infrastructure, they must not store any data, (ie. 'likes') that might be traceable back to any person whose actions may have generated that data. Such data should be stored in the event data of the data pod of that person.
- Event data: data that documents actions that you took: you liked a picture, you updated your nickname. These event records contain a number of universal fields such as date/time, action, target person, or asset but a service may also add additional custom fields to event data. All fields in the event data must have descriptions of that data that are meaningful to people without requiring specific or detailed knowledge of the service that defines those fields

## Storing data centrally
One of the primary goals for the data contract of any service must be to limit access to data to the maximum extent and minimize storing of the profile, network, and event data of members on systems of the service while still being able to deliver useful features. It is difficult to establish clear rules up front so to start, no central data storage is allowed except for:
* a search engine hosted by the service for profile data, such as first and last name, email address, phone number, employer or school, etc. 
* user-generated content, such as posts, pictures, videos, etc.
* data required to be stored centrally by the service because of regulations
We will create case studies to investigate what centralized data collection must be permitted to provide some of the basic capabilities of well-known social media services such as Facebook, TikTok, LinkedIn, Youtube and StackExchange.

As listed above, one feature that requires centralized storage is search; services are permitted to specify data fields that will be included in a centralized search engine and store references for that data back to the pod of the member_id. Other than search, the collected data must not be used for any other purpose. Accessing the data to which the search engine references must be from the data pod originating the data.

User-generated content can be stored either in the data pod or in infrastructure managed by the service. Various metadata (i.e. tags) and counters for things like 'likes' or 'flagged' need to be maintained to provide data to the algorithms that suggest content to users. Similarly, services may need such data to manage content on their service.

## Data Caching
The data contract may specify that caching of certain data is allowed by the service in order, how long cached data may be used before it expires and in which cases stale content may be used. The data cache must only be used to speed up access to a limited set of data. The data must always originate from data pods and a service may not modify the content in the cache. Stale content must not be used if a connection to the data pod can not be established. Services must not prefetch cache-able data from data pods, they should only request data from data pods at the time when the data is needed

## Data format
The services on a network specify each their own data contract, describing what data they collect and store in the pods. This specification is provided using [JSON Schema](https://json-schema.org/). JSON Schema does not have a facility to control access to data fields so JSON Schema will be augmented with additional fields that define the access, see the section on data access control below.
One challenge for the pod with the management of the data for services is that the data format is not known at the time of development of the code for the pod. The implementation of the reference pod will start off with supporting only simple data models stored as NoSQL documents in object storage and, as development progresses, will improve the support for more complex data models, potentially using more advanced storage technologies.
For practical implementation reasons, names of objects in the JSON Schema are not permitted to end in 'Byoda' or match any of the following terms:
- Query
- ObjectType
- Mutation
- Schema
- Field
- String
- Boolean
- Int
- filters
- depth
- relations
- created_timestamp
- updated_timestamp
- deleted_timestamp

## Data requests
To provide maximum flexibility in accessing the different data models of each service, pods will support a [GraphQL](https://graphql.org/) endpoint where the services and other members of the service can submit their data requests. Each data query will be checked against the data contract in the JSON Schema of the service. 

## Data access control
Each object in the JSON Schema can have access control defined. No access to the value of the object is allowed unless an access control property allows the access. Access is specified per entity type: Member, Network, AnyMember, Service, Everyone. The Network access type allows access to be limited to another member of the service with which the membership of the pod owner has a direct relation of the specified type. At this time, the Network Access control only allows access to people that the pod has a direct relation with. In the future, access will support granting people access that have a 'network distance' > 1. The access controls are:
- read: allows reading the data but does not allow persisting the data
- mutate: for objects
- update: for objects in an array
- delete: for objects in an array
- append: for objects in an array
- cache: services and pods may cache this content but it must be automatically purged from the cached after the expiration time defined in the contract
- persist: services must persist this data because of regulations or for providing support for their service.

