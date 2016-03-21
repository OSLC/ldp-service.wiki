# Overall Design
ldp-service is an Express middleware component that adds LDP capabilities to any Node/Express Web application. Like any other Express middleware component, routes are configured to direct HTTP requests to the ldp-service which is configured on a context URI that is the root LDPC for all accessible resources. 

# Configuration
ldp-service gets its configuration from the app in which it is used. 

    var ldpService = require('ldp-service');
    var app = express();
    app.use(ldpService(env));

The configuration information is minimally:

    {
        "scheme": "http",
        "host": "localhost",
        "port": 3000,
        "context": "/r",
        "mongoURL": "mongodb://localhost:27017/ldp"
    }

# [[ Persistence ]]

# [[Which RDF Store To Use]]

