Byoda will use the following standards:
- [JSON-LD](https://json-ld.org/): to describe the data contract between the service and its members. Additional properties will be included to enable fine grained data access
- [HTTP](https://www.w3.org/Protocols/)
- [REST](https://restfulapi.net/http-methods/) for the communication between pods and services
- [TLS](https://tools.ietf.org/html/rfc8446)
- [PKI certificates](https://tools.ietf.org/html/rfc5280) and keys

The client-server bits of [ActivityPub](https://www.w3.org/TR/activitypub/) look like something that can be leveraged. The federation part may not be needed a services and the pods of its members are one big federated system already.

Schemas from [schema.org](https://schema.org/) will be used extensively.

[ActivityStreams](https://www.w3.org/TR/activitystreams-core/) may provide a data schemas for actions.

The [Solid project](https://solidproject.org/) has done a lot of work on the de-centralized web and BYODA should leverage their work wherever possible