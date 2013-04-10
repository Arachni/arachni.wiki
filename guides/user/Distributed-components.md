# Distributed components (Dispatchers and Instances)

## Instance 

An **_Instance_** is a scanner server which can be operated via a [[Remote Procedure Call | RPC-API]]
protocol.

## [[Dispatcher | RPC-Server]]

A **_Dispatcher_** is a server which:

* Provides clients with _Instances_.
* Maintains a pool of _Instances_.
