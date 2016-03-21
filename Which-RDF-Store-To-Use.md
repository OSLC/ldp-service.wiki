See [[Persistence]] for a discussion on the persistence strategy for ldp-service and related services such as oslc-service. That page concludes that OSLC and LDP would benefit from using an RDF database that supports a SPARQL endpoint. This page looks at different RDF databases in order to determine which one to use for OSLC4JS.

Ultimately we don't want any OSLC or LDP client application to have any dependency on the persistence platform used by an OSLC4JS server. This should be hidden in the ldp-service implementation and not exposed through the RESTful APIs. Similarly we don't want the implementation of the oslc-service or ldp-service to be too tightly bound to a particular database implementation, relying on standard REST calls and SPARQL to isolate the service implementation from the database. This will facilitate substituting different RDF databases for different purposes. OSLC4JS could then start with something simple and cost effective to support a reference implementation. Then other branches could be built on something that provides higher QoS at potentially higher cost.

## Initial Requirements

These requirements are for the initial implementation of OSLC4JS, including oslc-service and ldp-service implementations. As such these are the minimal requirements for the database so that attention can be paid on OSLC and LDP. Subsequent implementations may address different requirements depending on what the OSLC and/or LDP application requirements might be.

1. Simple, standard, cost-effective RDF triple store that supports a SPARQL endpoint.
1. The ability to store and retrieve graphs of triples.
1. Can be deployed on Bluemix and possibly other Cloud platforms for flexible deployment targets
1. Can be accessed with rdflib.js, the preferred API for dealing with RDF in OSLC4JS applications