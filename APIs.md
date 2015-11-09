
### System Control APIs

**Status:** *Partially implemented*

Used in the Web GUI to get a overview of running agents and their stats and attributes (such as events in queue, log messages etc).

To be used in conjunction with event-flow APIs to get introspection into the data feeds.


### Bucket APIs

**Status:** *Not implemented*

Proposed for use as a storage API. Would be heavily inspired by the Zenobase API for buckets.


### Event-flow APIs (RPC)

**Status:** *Not implemented*

Using the REST API one can also create two types of objects used for interaction with the event-flow.

 - **Inflow Agents** are "virtual" agents which get feeded new events via REST requests.
   - The browser plugins for instance use Inflow Agents to get an entrypoint into the event-flow.
 - **Resources** make data in the available via REST (could be a PubSub with WebSockets)
   - There could be a simple kind of resource that simply returns a copy of the internal state of a configured agent (or published every event sent to a specific agent). Very useful for logging.

Take a look at the Zenobase API for inspiration.

All REST APIs could potentially also be written using WebSockets and therefore we should try to write code in such a manner that the same methods can easily be applied to WebSockets later.