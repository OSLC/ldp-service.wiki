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

1 Stay with current n3 data format: doesn't address the issues, but that's still an option
1 Use the jsonld.js data format: this would eliminate the transformation from n3.js format to/from jsonld.js format, but would introduce the need to address the missing jsonld.js parsers (only supports n-quads).
1 Use the rdflib.js IndexedFormula format: adds in memory basic graph query and provides RDF/XML parser, but still doesn't support simple MongoDB queries directly on the database. And rdflib.js use of jsonld.js for handling JSON-LD still results in an internal conversion and currently only supports reading, not writing JSON-LD.
1 Use JSON-LD source format: this can be parsed by JSON directly, is supported by jsonld.js, and would provide more convenient MongoDB queries. But it doesn't support the other required content types including RDF/XML and Turtle. 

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

1 **RDF Focus**: In-memory and persistent formats leverage RDF semantics and SPARQL query consistent with OSLC and LDP
best choice if you want to do SPARQL-like in-memory BGS queries on the RDF
        ideal implementation strategy: migrate jsonld.js to rdflib.js internal triple representation and use it add JSON-LD capabilities to rdflib.js
    JSON Focus: create parsers for jsonld.js for RDF/XML, Turtle and N-triples. n3 can do Turtle, rdflib.js has an RDF/XML parser
        best choice if you want to do sift.js in-memory queries on JSON
        ideal implementation strategy: use n3 to parse and convert to jsonld.js internal format, extract the RDF/XML parser from rdflib.js and convert to use jsonld.js internal format
If we consider the RDF vs JSON focus, then we're probably talking about SPARQL vs. MongoDB/sift.js. There may be other choices based on different NoSQL options, but the arguments are probably pretty similar. 

Some observations on each of the requirements above:

1. Any database can do CRUD operations on resources. And I don't really care what the stored data format is as long as the query interface is usable and the content types are supported. Since OSLC is built on LDP which is built on RDF and HTTP, that's a strong argument for an RDF-friendly persistence strategy.

1. Users tend to struggle with SPARQL, and IBM did its best to use Shapes to turn RDF into a typical visual structure query language for Jazz Reporting. However, I recall some pretty complex SQL queries and resistance to SQL adoption in the past. And is MongoDB query or sift.js really that much simpler than SPARQL, especially if the LDPRs are stored as n-triples in MongoDB (not JSON-LD)? I suspect not when used in production apps.

1. As LDP.js demonstrates, it is possible to use MongoDB to store LDP resources in n3 triples and use n3.js to provide the required content types - except RDF/XML which is required for Jazz products and OSLC2 compatibility. So this is a gap in the current n3/MongoDB implementation. 

1. There is currently no RDF storage service on Bluemix. This seems like a significant functional gap. Apache TDB, 4store, 5store, Stardog, Virtuoso, or many others are possible candidates. In the meantime, Bluemix apps can be configured to access storage services offered from other Cloud service providers. Starting this way might generate the demand necessary to establish an RDF service.

1. There are certainly production storage services for triple stores and other NoSQL databases. IBM has had some difficulties getting scalable performance for JRS using LQE. Its not clear what the contributing factors are, there are probably many. One possibility is the overhead of not using SPARQL directly and attempting to treat the triple store as a typical structured data storage model.

1. RDF and SPARQL are currently the only standards for NoSQL database and query language, and are native to RDF, the LDP resource format.

1. Clients typically get result sets from data queries which represent relatively unstructured name/value pairs that although easy to consume, are often a semantic mismatch with the applications models, views and/or controllers. But both SPARQL and MongoDB/sift.js support additional client-side (sub) queries. For SPARQL, a CONSTRUCT can be used to return a graph and then RDF APIs that support in-memory basic graph queries can be used to do additional rich queries on the client side. Similarly sift.js can be used to query tree-structured JSON. 

These observations lead me to conclude that OSLC/LDP would benefit greatly from using an RDF triple store for persistence that supported the required content types and standard SPARQL queries. This may not be true for other integration technologies, but it seems to be clearly the case for OSLC (for better or worse).

rdflib.js probably provides the closest RDF API to meet all the requirements. It supports all the content types (except the ability to write JSON-LD, but that's easily added), and has the in-memory basic graph query capability that makes getting information from RDF resources easier. This Node module is still being actively developed and is being lead by TBL himself.  Plus clients can still get JSON-LD and use sift.js to query that if they want. Its much harder to add SPARQL to a non-RDF or pseudo-RDF store to get both options. Its a bit bulky for browser-based clients. That could be a problem.