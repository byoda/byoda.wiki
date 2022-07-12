## Functionality

The data pod is the component on which the data of a person is stored. The data pod hosts 5 functionalities:
- Secure storage of personal data
- Host REST APIs for managing the account 
- Host GraphQL APIs for querying and managing the data
- Serving a web interface so a person can manage their data
- Running algorithms to leverage the personal data and APIs of services and APIs of other pods.
  - When we refer to an algorithm pod, it is a pod with only this last functionality

Pods may host additional functionalities such as mail or file servers but that will be outside the scope of the Byoda project.

## Cloud hosting

A pod can be hosted in a public cloud or on a device in the home of the person. When the pod is hosted in the public cloud, it will consist of a container and object storage. The pod hosts the APIs, the web interface, and the algorithms while all data persistence will be implemented through the object storage. Currently, the reference implementation of the pod supports Amazon Web Services, Microsoft Azure, and Google Cloud. As the data storage is abstracted in the code of the reference client, support for additional clouds can be easily implemented.

Many people may not want to run their own pod. A solution for them may be data trusts that host and manage the pods on behalf of persons while maintaining the strict security posture of the pod.

## Bootstrapping the pod

The [README of the Git repo for the reference client](https://github.com/StevenHessing/byoda-python/blob/master/README.md) describes the steps to get a pod up and running and join the 'Address Book' demo service.
 
## The storage buckets

There are two storage buckets, one for all public data and one for all other, private data. 
Access to the private storage bucket is restricted to the pod. The content in the private bucket can only be accessed by others via the GraphQL API on the pod.
The public storage bucket allows access by anonymous users with a URL to the specific content. Anonymous browsing of the public pod is not allowed. The pod will retrieve access logs for that publicly accessible content and generate event logs and counters to reflect that access.

## Database storage
The data specification of a service includes one or more data objects using [JSON Schema](https://json-schema.org/). The data pod will support multiple backends for storing this data. Minimum requirements for the data backend are support for:
* storage of JSON data
* search indexes for specified fields in the JSON data
* eventual data consistency
At this time, there is no requirement for transactions, strong data consistency, or high availability. The initial implementation will be storing JSON files under keys acting as 'folders' on storage buckets. The technology for searches and counters is being investigated.

