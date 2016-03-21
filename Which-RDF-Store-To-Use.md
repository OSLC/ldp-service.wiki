See [[Persistence]] for a discussion on the persistence strategy for ldp-service and related services such as oslc-service. That page concludes that OSLC and LDP would benefit from using an RDF database that supports a SPARQL endpoint. This page looks at different RDF databases in order to determine which one to use for OSLC4JS.

Ultimately we don't want any OSLC or LDP client application to have any dependency on the persistence platform used by an OSLC4JS server. This should be hidden in the ldp-service implementation and not exposed through the RESTful APIs. Similarly we don't want the implementation of the oslc-service or ldp-service to be too tightly bound to a particular database implementation, relying on standard REST calls and SPARQL to isolate the service implementation from the database. This will facilitate substituting different RDF databases for different purposes. OSLC4JS could then start with something simple and cost effective to support a reference implementation. Then other branches could be built on something that provides higher QoS at potentially higher cost.

## Initial Requirements

These requirements are for the initial implementation of OSLC4JS, including oslc-service and ldp-service implementations. As such these are the minimal requirements for the database so that attention can be paid on OSLC and LDP. Subsequent implementations may address different requirements depending on what the OSLC and/or LDP application requirements might be.

1. Simple, standard, cost-effective RDF triple store that supports a SPARQL endpoint.
1. The ability to store and retrieve graphs of triples.
1. Can be deployed on Bluemix and possibly other Cloud platforms for flexible deployment targets
1. Can be accessed with rdflib.js, the preferred API for dealing with RDF in OSLC4JS applications

## Choosing a Database

There are a number of RDF database possibilities to choose from, each explored briefly in the following sections.

### [rdfstore-js](https://github.com/antoniogarrote/rdfstore-js)

From the README:
> rdfstore-js is a pure Javascript implementation of a RDF graph store with support for the SPARQL query and data manipulation language. 

> The library is going right now through a major rewrite. Versions > 0.9.X must be considered development versions until version 1.0.0 is finished. Many features present in versions 0.8.X have been removed. Some of them, will be added in the next versions, other like the MongoDB backend will be discarded.

Looks interesting and supports the minimal requirements. But it hasn't had any updates in 7 months, despite the reference to an ongoing major rewrite. A quick attempt at getting a sample to work failed, possible wiht dependency issues for the devDependencies. Moving on...


