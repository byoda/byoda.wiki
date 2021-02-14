Services define what data they store in your data pod. The definition of the data uses the [JSON-LD](https://json-ld.org/) format. The data schema of [schema.org](https://schema.org/) are used. Support for additional data schema definitions can be considered.

## Data categories
Data can be roughly categorized in 4 groups:
- Profile data: your account identifier, your first name, your nickname, your address etc. Note that you are able to specify different values for profile data for different services so you can have 'alternate' profiles
- Network data: your relations with other persons or 'assets', such a videos, posts, pictures etc. Relations can be things like 'like', 'watched', 'is_family_member', 'is_colleague_of', 'is_friend_of' etc.
- Content data: videos, messages, posts, pictures etc. While services may store content on their own infrastructure, access to this content must be enforced as specified in the data contract. When services store content on their own infrastructure, they must not store any data, (ie. 'likes') that might be traceable back to any person whose actions may have generated that data. Such data should be stored in the event data of the data pod of that person.
- Event data: data that documents actions that you took: you liked a picture, you updated your nickname. This event records contain a number of universal fields such as date/time, action, target person or asset but a service may also add additional custom fields to event data. All fields in the event data must have descriptions of that data that is meaningful to people without requiring specific or detailed knowledge of the service that define those fields

## Data access security
Data access security is defined for the modals: Create ('CR'), Update ('U'), Delete ('D'), Read ('R') and Append ('A')
Data access for each data element or collection of data elements is granted to: 
- you: yes, you!
- service: the service that you have joined that defines its data schema
- relations: accounts that have joined the service and that you have a network relation with (think 'friend', 'sibling' or 'colleague')
- members: other accounts that have joined the service
- anonymous: anyone really

Each network has a service called 'default' that each person must join to use the services on that network. This is a custom service only used to manage your account and your profile data. The access permissions for that service are:

who|profile data|network data|content data|event data
---|---|---|---|---
you|CR.U.D.R.A.|N/A|N/A|CR.U.D.R.A.
service|-|N/A|N/A|-
relations|-|N/A|N/A|-
members|-|N/A|N/A|-
anonymous|-|N/A|N/A|-

## Data Caching
The data contract may specify that caching of certain data is allowed by the service or its members, how long cached data may be used and in which cases stale content may be used. Stale content must not be used if a connection to the data pod can not be established. Services must not pre-load cache-able data from data pods, they should only request data from data pods at the time when the data is needed