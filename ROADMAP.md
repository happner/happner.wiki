Startup
-------
- mesh is listening for client/endpoints before ready, components not started yet
- mesh cannot start if endpoint is not available, it should instead retry

Restarting
----------
- verify auto reconnect is fully functional for clients/endpoints
- events on disconnect/reconnect for clients/endpoints

Exchange/Events
---------------
- make available some detail of the caller client/mesh/component in the function being called
- Configured to cache events/method-requests when endpoint is **briefly** down
- Configured to **Error to method caller** properly when endpoint is down.

Endpoints
---------
- Ability to add and remove endpoints dynamically.

Optimization
-------------
- wildcard sorting/response caching
- LRU cache on client for keys
- path collapse on happn service, and publication of data change to listening client only once - listening client iterates through delegates 
 - on server side differentiate between socket and direct clients (socket gets signalled only once per publication cycle) 

Testing
-------
- full testing of happn and happner

Security:
---------------------------
- models
 - authenticate and authorise
 - just authenticate
 - open
- security credential propagation
- ttl on sessions

Web configuration and middleware
--------------------------------
- extend and upgrade
- allow declaration of external middleware (eg bodyParser)

Data and Storage
----------------
- levelDB plugin
- extend data "routes" to specify collection/table name

Miscellaneous
-------------
- happner proxy
- map remote happners into hostnames
- peer to peer / bidirectional mesh links
- automatic testing & benchmarking
- make Primus optional
- spinning up and config server of meshes (horizontal scaling etc.)
- support for Node.js 5+
- use happner.js config/autoload if defined when components: { name: {/* but nothing else */}
- config autoloader should validate format and error accordingly
- create asset packager as system module or accessable such that other components can add resources to the package from their own happner.js
- deal with large browser_crypto file (into cached /api/client and,or not served if no security and,or cachedd itself)
- MeshClient `logout()`
