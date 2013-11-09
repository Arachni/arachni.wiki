# RPC Server (Dispatcher) -- v0.4.6

Dispatchers are remote agents which provide you with scanner _Instances_ -- _Instances_
are the entities that actually perform the scans.

Its main job is to maintain a pool of [Instances](http://rubydoc.info/github/Arachni/arachni/Arachni/RPC/Server/Instance) and, whenever a clients issues a [dispatch](http://rubydoc.info/github/Arachni/arachni/Arachni/RPC/Server/Dispatcher#dispatch-instance_method)
RPC call, to pop one from the pool and pass its connection details (URL and authentication token)
to the client.

Just as importantly, it's responsible for never letting the pool deplete by replenishing it after every `dispatch` call.

Setting up Dispatchers across multiple machines allows you to spread out the workload
of many scans across multiple nodes.

_If you are interested in providing webappsec scanning services you can write
your own client using the [[RPC API]]._

* [Setup](#setup)
  * [Simple](#setup-simple)
  * [Grid](#setup-grid)
      * [Load balancing](#setup-grid-load-balancing)
          * [Example](#setup-grid-load-balancing-example)
      * [Line Aggregation](#setup-grid-line-aggregation)
          * [Example](#setup-grid-line-aggregation-example)
* [Security considerations](#security)
* [Help output](#help)

## <a id="setup" href="#setup">Setup</a>

### <a id="setup-simple" href="#setup-simple">Simple</a>

Starting a Dispatcher can be as simple as running: `arachni_rpcd`

This will bind on `localhost:7331` by default.

### <a id="setup-grid" href="#setup-grid">Grid</a>

A grid is a network of interconnected Dispatchers which can be quite useful when
dealing with large workloads.

In order to connect Dispatchers into a Grid you'll need to:

* Specify an IP address or hostname on which the Dispatcher will be accessible
    by the rest of the Grid nodes (i.e. other Dispatchers).
* Specify a neighbouring Dispatcher when running a new one.

After that, they will build and maintain their network themselves.

#### <a id="setup-grid-load-balancing" href="#setup-grid-load-balancing">Load balancing</a>

Load balancing is the default operation of the Grid; nomatter which member receives
the [dispatch](http://rubydoc.info/github/Arachni/arachni/Arachni/RPC/Server/Dispatcher#dispatch-instance_method) call, the Instance will be provided by the least burdened member.

This is completely transparent to the client and allows you to easily scale up
your operation by simply adding more Dispatchers to the Grid as necessary.

To (un)favor certain Dispatchers you can use the `--weight` option, the given float will
be multiplied against the load-balancing score of a Dispatcher and that product will serve
as the new score -- lower is better.

##### <a id="setup-grid-load-balancing-example" href="#setup-grid-load-balancing-example">Example</a>

Starting the first Dispatcher:

    arachni_rpcd --nickname="My Dispatcher" --address=192.168.0.1

Adding more in order to form a Grid:

    arachni_rpcd --nickname="My second Dispatcher" --address=192.168.0.2 --neighbour=192.168.0.1:7331

Lather, rinse, repeat:

    arachni_rpcd --nickname="My third Dispatcher" --address=192.168.0.3 --neighbour=192.168.0.2:7331
    arachni_rpcd --nickname="My fourth Dispatcher" --address=192.168.0.4 --neighbour=192.168.0.3:7331

#### <a id="setup-grid-line-aggregation" href="#setup-grid-line-aggregation">Line aggregation</a>

In addition to the default Grid setup requirements, line-aggregation also requires a bandwidth pipe
identifier used to distinguish between the different paths to the target web application.
This allows the system to identify independent bandwidth lines to the target in order to split the
workload in a way that will aggregate the collective bandwidth.

Line aggregation only takes effect when performing multi-Instance scans and the `:grid_mode`
option has been explicitely set to `:aggregate` (see [Instance#scan](http://rubydoc.info/github/Arachni/arachni/Arachni/RPC/Server/Instance#scan-instance_method)).

##### <a id="setup-grid-line-aggregation-example" href="#setup-grid-line-aggregation-example">Example</a>

Starting the first Dispatcher:

    arachni_rpcd --pipe-id="Pipe 1" --nickname="My Dispatcher" --address=192.168.0.1

Adding more in order to form a Grid:

    arachni_rpcd --pipe-id="Pipe 2" --nickname="My second Dispatcher" --address=192.168.0.2 --neighbour=192.168.0.1:7331

Lather, rinse, repeat:

    arachni_rpcd --pipe-id="Pipe 3" --nickname="My third Dispatcher" --address=192.168.0.3 --neighbour=192.168.0.2:7331
    arachni_rpcd --pipe-id="Pipe 4" --nickname="My fourth Dispatcher" --address=192.168.0.4 --neighbour=192.168.0.3:7331

### <a id="security" href="#security">Security considerations</a>

**This is very important, you should read it thoroughly.**

By default, all connections are performed over encrypted sockets using SSL.
This takes care of encryption but not authN/authZ which is a very important issue
when it comes to the Dispatcher.

The Dispatcher is a dispatch server, and as such, its focus is on maintaining a
pool of running servers, ready to be used at a moment's notice.
A major part of maintaining that pool is replenishing it once a dispatch call has
been performed -- i.e. when a server if pop'ed from the pool, another one must be pushed.

When you take into account that server shutdown is delegated to the client the
security issue becomes crystal clear.
Clients can easily [fork-bomb](http://en.wikipedia.org/wiki/Fork_bomb) the
machine on which a Dispatcher is running.

This makes it crucial to provide Dispatcher access to trusted clients *only*.
Sufficient authN/authZ can be achieved by either:

* Configuring the relevant SSL options for both the clients and dispatch servers.
* Rolling your own network security scheme via a VPN or something similar.

### <a id="help" href="#help">Help output</a>


The help output of the RPC server if fairly straightforward:

```
Arachni - Web Application Security Scanner Framework v0.4.6
   Author: Tasos "Zapotek" Laskos <tasos.laskos@gmail.com>

           (With the support of the community and the Arachni Team.)

   Website:       http://arachni-scanner.com
   Documentation: http://arachni-scanner.com/wiki


  Usage:  arachni_rpcd [options]

  Supported options:

    -h
    --help                      output this

    --address=<host>            specify address to bind to
                                    (Default: localhost)

    --external-address=<host>   specify the external address used to access this Dispatcher
                                    (Defaults to the value of '--address'.)

    --port=<num>                specify port to listen to
                                    (Default: 7331)

    --port-range=<beginning>-<end>

                                specify port range for the RPC instances
                                    (Make sure to allow for a few hundred ports.)
                                    (Default: 1025-65535)

    --reroute-to-logfile        reroute all output to a logfile under 'logs/'

    --pool-size=<num>           how many server workers/processes should be available
                                  at any given moment (Default: 5)

    --neighbour=<URL>           URL of a neighbouring Dispatcher (used to build a grid)

    --weight=<float>            weight of the Dispatcher

    --pipe-id=<string>          bandwidth pipe identification

    --nickname=<string>         nickname of the Dispatcher

    --debug


    SSL --------------------------

    (All SSL options will be honored by the dispatched RPC instances as well.)
    (Do *not* use encrypted keys!)

    --ssl-pkey   <file>         location of the server SSL private key (.pem)
                                    (Used to verify the server to the clients.)

    --ssl-cert   <file>         location of the server SSL certificate (.pem)
                                    (Used to verify the server to the clients.)

    --node-ssl-pkey   <file>    location of the client SSL private key (.pem)
                                    (Used to verify this node to other servers.)

    --node-ssl-cert   <file>    location of the client SSL certificate (.pem)
                                    (Used to verify this node to other servers.)

    --ssl-ca     <file>         location of the CA certificate (.pem)
```
