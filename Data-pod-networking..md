Data pods are expected to be mostly hosted in public clouds and reachable through a public IPv4 or IPv6 address. Alternatively you may decide to host your data pod in your home network but you will need to make the data pod reachable from the Internet via your ISP-assigned IP address. 

Each BYODA network uses its own unique domain name. Here we'll use 'byoda.net' as example.
- The data pod registers itself with the directory service of the network
- The directory service creates a DNS A and/or AAAA record with FQDN [account_id].accounts.byoda.net pointing to the client IP address of the connection from the data pod
  - The DNS servers of the directory service will not allow DNS clients to perform an AXFR request against any (sub-)domain under byoda.net.
- The data pod then may request a new certificate or the renewal of an existing TLS certificate for that domain from the Let's Encrypt CA.
- If you want to access functionality in your data pod, you can use an app or your browser to create a connection secured with TLS on the server side by connecting to https://[account_id].accounts.byoda.net/

When you join a social media service, you have the option to re-use your account_id as the member_id for that service. Alternatively, you can select to enhance your privacy and use a unique identifier as your member_id. If you go for the latter option, your data pod will register the member_id with the network directory service. The network directory service will then create a DNS record under [member_id].service-<service>.byoda.net and will assist in obtaining or renewing a TLS certificate for that FQDN from Let's Encrypt. The data pod then registers that FQDN with the social media service. When you create a network relation with another person then you will communicate your member URL to that person and the data pod will store that URL in its network datastore. Using this solution, both the social media service and your network relations will know how to access functionality of your data pod.

There is however still a privacy issue with this setup as both the FQDN for the account_id and the FQDN for the membership_id point to the same public IP address and social media services and bad actors in the byoda network could correlate the membership_id to the account_id. If absolute privacy is required then you can create a second data, which would get its own account_id and be in no way be traceable to your first data pod. 
The drawback of this solution is that you'll need to manage two separate accounts with two data pods.

Other options to be considered:
1: use a VPN provider for both inbound and outbound connections, where inbound connections are TCP proxied by the VPN provider to the data pod. This either requires a second public IP address per data pod or a DNS record and corresponding TLS certificate would have to be shared by multiple data pods.
2: use a VPN provider for both inbound and outbound connections, where inbound connections are HTTP proxied by the VPN provider to the data pod. This enables the VPN provider to look at the decrypted HTTP traffic, which requires a rather high confidence that the VPN provider or someone who hacked the systems of the VPN provider or a party that has a wiretapping order for the systems of the VPN provider does not look at the HTTP requests and payloads communicated over the HTTP connection.
