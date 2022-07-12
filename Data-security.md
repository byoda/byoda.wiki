## Data access security
The Pod controls access to the data for the services stored in the Pod based on access controls. The access controls are defined in the service contract for each of the services. After evaluating the data requested by a client against these access controls, the Pod may return no data or some or all of the requested data.

The access controls consist of one or more defined entities, with for each entity a list of actions that are
permitted. Each of the actions may support some specifiers that provide additional info on how data may be used. The supported entities are:
- member: The membership in the Pod of the service, or, in other words, you; the owner of the pod
- service: The person or organization hosting the service
- network: someone that you have a network relation with. This entity supports two specifiers:
  - distance (integer, n>=1, default=1): some other member who you have a network path in your social graph with, with a maximum distance of 'n'. The current implementation only supports a distance of 1.
  - relation (string with regular expression, defaults to None): the relation with the members in your social graph must match this regular expression. If not specified, all relations are permitted access
- any_member: Any person who has joined the service
- anonymous: Anyone, regardless of whether or not they provided credentials to authenticate their data request

The following actions are supported:
- read with specifier:
  - cache (int: seconds or string with "4h", "600s", "1d" etc., defaults to 14400 seconds): how long may the requesting entity cache the data
- update, no specifiers
- delete: delete the records matching the value of the specified filters
- append: add an entry to an array
- persist: allow the client to persist this data. This action is only supported for the 'service' entity. This action must only be used for data that the service needs to reach out to members when there is a problem with the service or with someone's membership of the service, ie. the email address and the member_id of the membership.
- search: special case to allow services to provide a search function
