BYODA uses a massively distributed architecture to accomplish its goals. Initially, the BYODA architecture consists of the components described below but it is likely that additional components will be added later on during the development of the platform.

## The network directory
The network directory provides registration and service discovery functionality through REST APIs to enable the various actors in the network to find each other. It acts as issuing certificate authority for the network and manages DNS hosting records.

## The data pod
This is an application and storage server that securely stores your data and makes it available to services per the data contract that you have agreed to with these services. Each person has their own dedicated pod, secured with their own credentials, and only with those credentials do you get unrestricted access to the data stored in the pod. The data stored in the pod is encrypted and can only be decrypted with the security keys that were used to encrypt the data.

Most pods will be running in the public cloud so that services can access the data 24x7 although some users may decide to run the pod in their home network. You can backup your pod to backup media so that if the data gets lost, the backup together with the protection keys can be used to restore the pod. Pods register themselves with the network directory to get a DNS record created for them and to get their account cert signed by the network issuing CA. Pods host REST APIs to allow a web app or mobile client to manage the POD remotely and tell the pod to join or leave services.

The application stack on pods is not prescribed. The BYODA project will implement a reference pod but alternative implementations are encouraged. 

You can run your own data pod or join a data trust that hosts the pod for you. In either case, nobody has access to the data in your pod.

## The algorithm pod
This is an application you run either on your computer, on a device in your home network, or on a public cloud. It has full access to your data and select access to data of other people, depending on which services you are a member of and what the data contracts of those services specify. With this data, algorithms running in the pod can recommend content to you. You decide which algorithms get executed in your pod.

## Services and their servers
Each service specifies a data contract that documents which of your data it can access and what data it stores on your data pod. Services can call APIs on your pod, authenticate themselves and collect data from your pod, or store data in your pod as defined by the data contract. Services may operate content servers that store user-generated content and track how many people have accessed, liked, consumed, etc. that content but this tracking must be anonymized. 

At this time, services may not store data about relations between people or between people and assets. Such data must only be stored in data pods. To allow network discovery such as finding friends-of-friends, the data contract can specify that a service may perform an API call to your pod that causes your pod to call APIs of data pods of persons that you have a social network relation with. 

## Applications and websites
Services can offer applications and websites (jointly referred to as apps) to members of the service. Wherever applicable and possible, these apps should directly communicate with data pods for reading and writing data to the pods, using a secret specific to the membership of that service to authenticate the apps to the data pod. The flow of data should not be routed from the apps via servers run by the service to the data pods.

## Service memberships
You can instruct your data pod to join one or more services using the Account REST APIs hosted on the pod. By joining a service, you accept the (version of the) data contract proposed by the service. Your membership gets a unique identifier that gets registered in DNS. It is this DNS record that other pods or the service use to call APIs on your pod, providing a limited amount of privacy between your memberships. Your pod will also create a membership cert and get that cert signed by the Membership CA operated by the service. The pod will host a GraphQL API for each of its memberships. The data model for the GraphQL API for each service is derived from the data contract of the service.