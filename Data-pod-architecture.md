## Functionality

The data pod is the component on which the data of a person is stored. The data pod hosts 5 functionalities:
- Secure storage of personal data
- Host REST APIs for managing the account 
- Host GraphQL APIs for managing and leveraging the data
- Serving a web interface so a person can manage their data
- Running algorithms to leverage the personal data and APIs of services and APIs of other pods.
  - When we refer to an algorithm pod, it is a pod with only this last functionality

Pods may host additional functionalities such as mail or file servers but that will be outside the scope of the Byoda project.

## Cloud hosting

A pod can be hosted in a public cloud or on a device in the home of the person. When the pod is hosted in the public cloud, it will consist of a k8s pod and object storage. The container pod hosts the APIs, the web interface, and the algorithms while all data persistence will be implemented through the object storage. The goal is to have both the major clouds supported as well as smaller web hosters through a storage abstraction layer in the Byoda software stack. 
The initial implementation will target the AWS cloud, with a pod running in the AWS Fargate service.
Many people may not want to run their own pod. A solution for them may be data trusts that host the pods on behalf of persons while maintaining the strict security posture of the pod.

## Bootstrapping the pod

The outline for the process of bootstrapping a pod is:
- The person provisions an account on the public cloud
- The person runs a tool to create the container service for hosting the pod and two storage buckets, one for private data and one for public data. It creates a public IP address for the VM.
  - The pod leverages cloud managed identity to access the bucket
- The pod launches the podserver app. The pod reads the environment variable for the buckets to use for storage. The pod server checks if all required files are available in the bucket for the private pod to launch the API server and the web interface. If those files are not available, the pod:
  - reads the environment variable to learn which network to join, by default it will join the 'byoda.net' network
  - creates a private key and certificate signing request (CSR) for an account in the network and store it in the bucket
  - calls the POST /api/v1/network/account API to request the signed cert for the CSR and stores it in the bucket
  - creates a private key and CSR for a Let's Encrypt TLS cert and stores it in the bucket
  - (Calls the Let's Encrypt APIs to request the cert using DNS auth and retrieves the DNS challenge)
  - calls the PUT /api/v1/network/account API to create a DNS record for the Let's Encrypt DNS challenge
  - (calls the Let's Encrypt API to retrieve the signed cert for the CSR and stores it in the bucket)
  - launches the web interface, configuring authenticated access based on environment variables set for the pod for a username and an encrypted password

The person can now start using the pod, provide initial data for the 'default' service, join additional services and determine what security level they want for each joined service.
 
## The storage buckets

There are two storage buckets, one for all public data and one for all other, private data. 
Access to the private storage bucket is restricted to the pod. The content in the private bucket can only be accessed by others via APIs on the pod.
The public storage bucket allows access by anonymous users with a URL to the specific content. Anonymous browsing of the public pod is not allowed. The pod will retrieve access logs for that publicly accessible content and generate event logs and counters to reflect that access.

## Database storage
The data specification of a service includes one or more data objects using [JSON Schema](https://json-schema.org/). The data pod will support multiple backends for storing this data. Minimum requirements for the data backend are support for:
* storage of JSON data
* search indexes for specified fields in the JSON data
* eventual data consistency
At this time, there is no requirement for transactions, strong data consistency, or high availability. The initial implementation will be storing JSON files under keys acting as 'folders' on storage buckets. The technology for searches and counters is being investigated.

