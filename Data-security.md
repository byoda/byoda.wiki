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
you|CR.U.D.R.A.|N/A|CR.U.D.R.A.|CR.U.D.R.A.
service|-|N/A|N/A|-
relations|-|N/A|N/A|-
members|-|N/A|N/A|-
anonymous|-|N/A|N/A|-