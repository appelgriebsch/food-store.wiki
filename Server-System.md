### Scenario

The dedicated server / presentation system will be used to:

* host the background services like the various node.js web services and the Apache CouchDB
* run a presentation of the projects in the Wincor Nixdorf Research & Innovation team
* show a demonstration of the workings of the gesture control with the leap motion device 

### HW/SW specs

**TODO: HW specs**

Following SW setup is required:

1. Apache CouchDB >= 1.5.0 - for details check [database documentation](Database-Documentation.md)
1. Node.js >= 0.10.21 - for details check the [REST API](REST-API.md)
1. Process Manager for node.js on production system (e.g. pm2.io (*nix), NSSM (Windows))
1. [Exchanged QR Code Data](QR-Codes.md)
