Byoda will use the following standards:
- JSON-LD: to describe the data contract between the service and its members. Additional properties will be included to enable fine grained data access
- HTTP/REST for the communication between pods and services
- TLS for transport layer security, as described in RFC5280

The client-server bits of [ActivityPub](https://www.w3.org/TR/activitypub/) look like something that can be leveraged. The federation part may not be needed a services and the pods of its members are one big federated system already.