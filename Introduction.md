# Introduction
### Summary
After reading this introduction you should have a general idea how this protocol implementation works and can be used in your application.

### Structure
C4 Protocol is a Remote Procedure Call(RPC) wrapper around the INF3 Connect 4 String protocol. Instead of manually generating and parsing Strings a client simply executes a method and the corresponding method gets called on the server and vice versa. The wrapper takes care of converting the Java types to Strings and parsing the Strings to Java types. The function groups are splitted in Client, which are the commands a server can send to a client, and Server, which are the commands a client can send to the server. E.g. for the core functionality you have.
> CoreClient server -> client
> CoreServer client -> server
