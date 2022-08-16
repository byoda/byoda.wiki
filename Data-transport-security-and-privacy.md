The primary means of securing data between pods and services is TLS, just as it is for the web. We use a private CA for the pods, the APIs of a service, and the network API. Let's Encrypt has rate limits in the certificates per domain that prevent us from using a well-known CA.

For service-to-pod and intra-pod communication, the root CA of a BYODA network will be used as the trusted CA. To maximize privacy, data pods will generate a TLS certificate for each membership of a service. 

There are two options to connect with your browser to your pod: You can use proxy.byoda.net, which has a Let's Encrypt cert, to proxy traffic to your pod. Alternatively, if you own a domain, you can use this domain as a 'custom domain' for your pod.