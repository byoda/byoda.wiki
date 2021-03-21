In order of descending priority:
1. The directory server
2. API server in data pod on a VM on Azure
3. Develop the 'default' service
   - this requires initial definition of data model but access to all data is restricted
4. Develop the address book service
   - this requires definition of different levels access to subsets of data
5. events logs and counters for actions in the pod
6. hosting of algorithms

Additionally, in parallel additional functionalities can be developed
- support for additional clouds 
- data pod on home device