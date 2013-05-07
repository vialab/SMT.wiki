This is a guide to getting started with SMT, it covers the concepts and use of the basic operations.

### TouchClient
The TouchClient is the core of SMT, and controls adding and removing of Zones, and runs the different back-ends for Multi-Touch support.

TouchClient.init(...) will start SMT, and should be placed in your sketch's setup()

### Zone
The Zone is the main Object used in SMT, each one controlling having methods for drawing it and interacting with it.