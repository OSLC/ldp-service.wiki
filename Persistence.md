# Current Persistence Approach

ldp-service currently stores triples in the MongoDB database using the native n3.js format. It uses jsonld.js to parse the JSON-LD, then converts its internal representation into n3 triples.  This was done to utilize n3.js’s parsers. Sam and Steve’s approach was motivated by [Experimenting with MongoDB as an RDF Store](http://www.dotnetrdf.org/blogitem.asp?blogID=35) by Rob Vesse. MongoDB represented a simple, attractive and accessible DBMS solution, and Rob's approach to supporting RDF in MongoDB seemed workable for a simple LDP implementation. 

Some details on the current implementation:

- The ldp-service MongoDB database is a single MongoDB collection of resources.
- Since there is only one MongoDB collection, the all references are within that same collection, so there is never any need for a join.
- Each resource is a separate readable and writable item in the MongoDB collection.
- Each LDPC is also a a separate entry in the MongoDB collection, it is not a separate MongoDB collection
- Child elements (LDPRs and nested LDPCs) have a JavaScript containedBy property to link to their parent LDPC
- Each element (LDPR and LDPC) has a small set of JavaScript properties and an array of triples that are the n3.js internal parsed representation of the RDF resource.

# The motivation to change

Although this persistence strategy works fine, there are some reasons to look for alternatives:

- non-RDF apps can't use simple HTTP requests to get JSON that they might find more useful
- The n3.js triples are not a standard format, indeed rdflib.js and jsonld.js use similar but different and incompatible internal representations making it inconvenient to use these packages together
- There are a number of transformations that have to be done to get in-memory JSON.
- Simple MongoDB queries can't be done against the LDPC collections to access members because the resource data is stored in triples, not a JSON tree structure more appropriate for MongoDB queries

If we wanted to stick with this same architecture, but address some of these issues, we could consider changing the resource stored data format. Some possibilities might be:

1. Stay with current n3 data format: doesn't address the issues, but that's still an option
1. Use the jsonld.js data format: this would eliminate the transformation from n3.js format to/from jsonld.js format, but would introduce the need to address the missing jsonld.js parsers (only supports n-quads).
1. Use the rdflib.js IndexedFormula format: adds in memory basic graph query and provides RDF/XML parser, but still doesn't support simple MongoDB queries directly on the database. And rdflib.js use of jsonld.js for handling JSON-LD still results in an internal conversion and currently only supports reading, not writing JSON-LD.
1. Use JSON-LD source format: this can be parsed by JSON directly, is supported by jsonld.js, and would provide more convenient MongoDB queries. But it doesn't support the other required content types including RDF/XML and Turtle. 

# Requirements

The format changes above are all based on continuing to use MongoDB for persistence and only differ in the format of the JSON object that is used to represent the LDPR in the database. Since none of these is entirely satisfactory, we may wish to look for additional alternatives. In order to do so, we should start with a list of the requirements for the OSLC/LDP persistent store.

1. Be able to do CRUD operations on at least Linked Data resources, but also non-RDF resources
1. Support (hopefully standard) query on Linked Data resources
1. Support read and write of Turtle, JSON-LD, RDF/XML and optionally n3 content types
1. Be able to deploy apps using ldp-service in Bluemix
1. Have sufficient performance and scalability that at least simple integration apps can be quickly and easily created
1. Be sufficiently standard or common that swapping out a different persistence technology for production purposes would not be too difficult
1. Be useful for client and server side application components

Possibly the key question is what should the query interface be? There are two broad choices depending on what we want to do with the parsed results:

1. **RDF Focus**: In-memory and persistent formats leverage RDF semantics and SPARQL query consistent with OSLC and LDP
1. **JSON Focus**: In-memory and persistent formats leverage JSON and MongoDB query and sift.js consistent with JavaScript

If we consider the RDF vs JSON focus, then we're probably talking about SPARQL vs. MongoDB/sift.js. There may be other choices based on different NoSQL options, but the arguments are probably pretty similar. 

Some observations on each of the requirements above:

1. Any database can do CRUD operations on resources. We don't really care what the stored data format is as long as the query interface is usable and the OSLC content types are supported. Since OSLC is built on LDP which is built on RDF and HTTP, that's a strong argument for an RDF-friendly persistence strategy.

1. Users tend to struggle with SPARQL, and IBM did its best to use Shapes to turn RDF into a traditional visual structured query language for Jazz Reporting. However, I recall some pretty complex SQL queries and resistance to SQL adoption in the past. And is MongoDB query or sift.js really that much simpler than SPARQL, especially if the LDPRs are stored as n-triples in MongoDB (not JSON-LD)? I suspect not when used in production apps.

1. As the current ldp-service demonstrates, it is possible to use MongoDB to store LDP resources in n3 triples and use n3.js to provide the required content types - except RDF/XML which is required for Jazz products and OSLC2 compatibility. So this is a gap in the current n3/MongoDB implementation. 

1. There is currently no RDF storage service on Bluemix. There are many possible candidates including Apache TDB, 4store, 5store, Stardog, Virtuoso, or many others. In the meantime, Bluemix apps can be configured to access storage services offered from other Cloud service providers. Starting this way might generate the demand necessary to establish an RDF Bluemix service.

1. There are certainly production storage services for triple stores and other NoSQL databases. Some applications have noted performance and scalability issues with Jena, and performance problems with complex SPARQL queries. There could be many reasons for this, including perhaps attempting to coerce a closed-world structured view on open-world linked data.

1. RDF and SPARQL are currently the only standards for NoSQL database and query language, and are native to RDF, the OSLC and LDP resource format.

1. Clients typically get result sets from data queries which represent relatively unstructured name/value pairs that although easy to consume, are often a semantic mismatch with the applications models, views and/or controllers. But both SPARQL and MongoDB/sift.js support additional client-side (sub) queries. For SPARQL, a CONSTRUCT query can be used to get a graph and then RDF APIs that support in-memory basic graph queries can be used to do additional rich queries on the client side. Similarly sift.js can be used to query tree-structured JSON. 

These observations seem to lead to the conclusion that OSLC/LDP would benefit greatly from using an RDF triple store for persistence that supported the required content types and standard SPARQL queries. This may not be true for other integration technologies, but it seems to be clearly the case for OSLC and LDP (for better or worse).

Summarizing:

RDF Focus (Leaning here)

Pros:

- powerful BGS query capability
- rdflib.js has most capabilities and has recently been getting updates/contribution
- already parses RDF/XML, Turtle, and JSON-LD

Cons:

- large and may not be a browser-friendly technology for local client development
- RDF BGS queries are cumbersome and unfamiliar to many developers
- Can’t serialize JSON-LD
- No support for processing JSON-LD other than parsing into a KB

JSON Focus:

Pros:

- more familiar to developers
- could be directly queried using MongoDB if that was the persistence format too
- query with sift.js (MongoDB like query language, not SPARQL-like)
- Smaller, more browser friendly

Cons:

- Not native RDF queries, so not leveraging the direct power of RDF and linked-data.
- Structural queries are subject to no longer working if the structure changes
- Doesn’t pars RDF/XML, Turtle or n-triples.
- Not possible to ever introduce inferencing.
- APIs could not be easily built directly on a triple store 

# Implementation Strategy

Let's look at possible implementation strategies for the RDF and JSON approaches.

## RDF Focus

There are a number of Node modules that support RDF capabilities. 

[jsonld.js](https://github.com/digitalbazaar/jsonld.js)

- provides the ability to read and write JSON-LD resources
- supports expansion and compaction of JSON-LD as defined in the [JSON-LD Specification](http://json-ld.org/spec/latest/)
- is relatively small and can be used in browser-based apps
- may be preferred in client-side or browser-based apps because its JSON
- supports extensible parsers, but only provides support for n-quad parsing out of the box

[n3.js](https://github.com/RubenVerborgh/N3.js/)

- Provides a fast, simple and easy to use parser and serializer for  Turtle, TriG, N-Triples and N-Quads
- Doesn't support any in-memory graph query
- Doesn't support RDF/XML

[rdflib.js](https://github.com/linkeddata/rdflib.js/)

- probably provides the closest RDF API to meet all the requirements
- preferred by server side apps that wish to directly leverage RDF semantic capabilities
- supports all the content types (except the ability to write JSON-LD, but that's easily added)
- has the in-memory basic graph query capability that makes getting information from RDF resources easier
- is still being actively developed and lead by Tim Berners-Lee
- clients can still get JSON-LD and use sift.js to query that if they want. Its much harder to add SPARQL to a non-RDF or pseudo-RDF store to get both options
- already includes jsonld.js for parsing JSON-LD.
- its a bit bulky for browser-based clients

So rdflib.js looks like the best starting point for the RDF focus approach, based on the number of supported content types/parsers, and the ability to do in-memory basic graph queries. This reduces the gap between queries made on RDF triple stores using SPARQL, and in-memory queries on the HTTP parsed entity response bodies. Both use similar technology and RDF semantics.

To use rdflib.js for OSLC and LDP the following tasks may need to be addressed:

1. Migrate jsonld.js to rdflib.js internal representation so that jsonld.js can be used to directly parse and serialize JSON-LD without going through an in-memory data transformation of all the triples.
1. Alternatively implement the rdflib IndexedFormula to jsonld data set transform to support a JSON-LD serializer.
1. Explore using rdflib.js in a browser application to ensure there are no show stoppers.
1. Push my change to rdflib.js to the main development branch that provides proper parsing of XMLLiterals.
1. Migrate ldp-service to use and RDF triple store that supports a SPARQL endpoint for persistence, not MongoDB

## JSON Focus

This is perhaps a less expensive, but less capable approach since there's no support for SPARQL queries. ldp-service could continue using MongoDB for persistence, but there would be some work to support more of the OSLC and LDP requirements.

1. Create jsonld.js parsers for Turtle, N3 and RDF/XML. 
1. For Turtle and N3, use n3.js to parse the source and then convert the n3 internal representation to jsonld.js internal triple data format.
1. For RDF/XML, fork the RDF/XML parser from rdflib.js and update it to create the jsonld.js internal triple data format.
1. Change the stored data format in MongoDB for LDP resources to JSON-LD instead of n3 triples. This reduces the data conversions for JSON-LD (the most common content type) and allow MongoDB query to be more easily used to query the database directly. sift.js would be used to do similar queries on in-memory JSON objects.