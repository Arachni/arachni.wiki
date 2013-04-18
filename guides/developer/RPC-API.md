## Version 0.4.2

First of all, you should take a look at the [Arachni-RPC](https://github.com/Arachni/arachni-rpc)
protocol itself, especially its [design specification](https://github.com/Arachni/arachni-rpc/wiki).

To provide functional examples of RPC interaction, I'll be using the
[pure Ruby client implementation](https://github.com/Arachni/arachni-rpc-pure)
of the Arachni-RPC protocol.

The [RPC API of the Instances](http://rubydoc.info/github/Arachni/arachni/Arachni/RPC/Server/Instance)
is well documented and contains all the info you'll need.

The only clarification required is about obtaining an Instance and maybe a couple
of examples to show you what controlling an Instance would look like.

1.  [Connect to an Arachni RPC Dispatch server](#dispatcher-connect)
2.  [Request an Arachni instance](#dispatcher-dispatch)
3.  [Connect to the Instance](#instance-connect)
4.  [Talking to the service handler](#instance-service)

### Setting up the test environment

First of all, install the Arachni-RPC Pure client:

```
gem install arachni-rpc-pure
```

Now, we'll need to run an Arachni RPC Dispatcher to have something to work and play with.

```
$ arachni_rpcd
Arachni - Web Application Security Scanner Framework v0.4.2
   Author: Tasos "Zapotek" Laskos <tasos.laskos@gmail.com>

           (With the support of the community and the Arachni Team.)

   Website:       http://arachni-scanner.com
   Documentation: http://arachni-scanner.com/wiki


Arachni - Web Application Security Scanner Framework v0.4.2
   Author: Tasos "Zapotek" Laskos <tasos.laskos@gmail.com>

           (With the support of the community and the Arachni Team.)

   Website:       http://arachni-scanner.com
   Documentation: http://arachni-scanner.com/wiki


I, [2012-08-28T05:29:39.412457 #23997]  INFO -- System: RPC Server started.
I, [2012-08-28T05:29:39.412557 #23997]  INFO -- System: Listening on localhost:1605
[...lots of similar output...]
```

This is what happens when no options have been set; the default port is `7331`.

### <a id="dispatcher-connect" href="#dispatcher-connect">Connect to an Arachni RPC Dispatch server</a>

```ruby
require 'arachni/rpc/pure'

dispatcher = Arachni::RPC::Pure::Client.new(
    host: 'localhost',
    port:  7331
)
```

### <a id="dispatcher-dispatch" href="#dispatcher-dispatch">Request an Arachni instance</a>

```ruby
# Request for an instance to be dispatched.
instance_info = dispatcher.call( 'dispatcher.dispatch' )
# =>
#    {
#        "token" => "bb5c94d2bd298cecf9da52421c0c0b71",
#        "pid" => 26550,
#        "port" => 62039,
#        "url" => "localhost:62039",
#        "owner" => "unknown",
#        "birthdate" => 2013-03-30 04:34:26 +0200,
#        "starttime" => 2013-03-30 04:36:24 +0200,
#        "helpers" => {}
#    }
```

### <a id="instance-connect" href="#instance-connect">Connect to the Arachni RPC instance</a>

```ruby
host, port = instance_info['url'].split( ':' )
instance = Arachni::RPC::Pure::Client.new(
    host:  host,
    port:  port,
    token: instance_info['token']
)

# Makes it easier to perform RPC calls, allows calling `service.method_name`
# instead of `instance.call( 'service.method_name' )`.
service = Arachni::RPC::RemoteObjectMapper.new( instance, 'service' )
```

**In order to successfully authenticate yourself to the instance don't forget
to include the authentication token.**

### <a id="instance-service" href="#instance-service">Talking to the service handler</a>

To make things easier, the [service](http://rubydoc.info/github/Arachni/arachni/Arachni/RPC/Server/Instance)
handler of the RPC Instance exposes a number of methods which provide the most
commonly used functionality.
That way, you won't have to talk directly to the more specialized, and often
more complicated, system components (like the Framework, Module manager, Plugin
manager, etc.).

Let's see how one would go about performing a few calls.

```ruby
service.list_modules
```

To call a server-side method with parameters you simply pass those parameters to
the `#call` method of the RPC client, like so:

```ruby
service.progress without: :stats
```
