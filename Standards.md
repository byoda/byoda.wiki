Byoda will use the following standards:
- [JSON-LD](https://json-ld.org/): to describe the data contract between the service and its members. Additional properties will be included to enable fine grained data access
- [HTTP/REST](https://restfulapi.net/http-methods/) for the communication between pods and services
- [TLS](https://tools.ietf.org/html/rfc5280) for transport layer security, as described in RFC5280

The client-server bits of [ActivityPub](https://www.w3.org/TR/activitypub/) look like something that can be leveraged. The federation part may not be needed a services and the pods of its members are one big federated system already.