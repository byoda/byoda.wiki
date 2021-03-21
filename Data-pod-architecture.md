## Functionality

The data pod is the component on which the data of a person is stored. The data pod hosts 4 functionalities:
- Secure storage of personal data
- Host APIs for managing and leveraging the data
- Serving a web interface so a person can manage their data
- Running algorithms to leverage the personal data and APIs of services and APIs of other pods.
  - When we refer to an algorithm pod, it is a pod with only this last functionality

Pods may host additional functionalities such as mail or file servers but that will be outside the scope of the Byoda project.

## Cloud hosting

A pod can be hosted in a public cloud or on a device in the home of the person. When the pod is hosted in the public cloud, it will consist of a k8s pod and object storage. The k8s pod hosts the APIs, the web interface and the algorithms while all data persistence will be implemented through the object storage. The goal is to have both the major clouds supported as well as smaller hosters through a storage abstraction layer in the Byoda software stack. 
The initial implementation of the pod will target running the pod on a provisioned VM to keep costs down as public clouds support shared-core VMs but not yet shared-core pods. 
The initial implementation will target the Azure cloud. To unify terminology across clouds, we will refer to Azure 'B' SKUs as shared-core SKUs and Azure storage accounts as buckets.

## Bootstrapping the pod

The outline for the process of bootstrapping a pod is:
- The person provisions an account on the public cloud
- The person accepts the Let's Encrypt Terms of Service
- The person runs a tool to create the VM for hosting the pod and the bucket to storage the data. It creates a public IP address for the VM.
  - The pod leverages cloud managed identity to access the bucket
  - a cloud-init script is used to install docker on the VM and to download and run the pod with certain environment variables
- The pod launches the podserver app. The pod reads the environment variable for the bucket to use for storage. The pod server checks if all required files are available in the bucket to launch the API server and the web interface. If those files are not available, the pod:
  - reads the environment variable to learn which network to join, by default it will join the 'byoda.net' network
  - creates a private key and certificate signing request (CSR) for an account in the network and store it in the bucket
  - calls the POST /api/v1/network/account API to request the signed cert for the CSR and stores it in the bucket
  - creates a private key and CSR for a Let's Encrypt TLS cert and stores it in the bucket
  - Calls the Let's Encrypt APIs to request the cert using DNS auth and retrieves the DNS challenge
  - calls the PUT /api/v1/network/account API to create a DNS record for the Let's Encrypt DNS challenge
  - calls the Let's Encrypt API to retrieve the signed cert for the CSR and stores it in the bucket
  - launches the web interface, configuring authenticated access based on environment variables set using cloud-init for a username and an encrypted password

The person can now start using the pod, provide initial data for the 'default' service, join additional services and determine what security level they want for each joined service.
 

