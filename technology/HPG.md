# High Performance Grid (HPG)

**To grasp the HPG operation you must first familiarise yourself with the [[distributed components | Distributed-components]]
of the system as the grid basically extends their functionality.**

In order for the HPG to operate the following 2 conditions must be met:

* all nodes (Dispatchers) must be aware of their peers' presence, location, information and operational statistics
* workload must be **efficiently** distributed across Instances

The trick word here is **efficiently**; blindly distributing the workload would
yield some performance gains even in the worst of circumstances but it wouldn't be enough
to justify the development cost of the system.
<br/>
<br/>
Fortunately, it was not that hard to adjust the distribution algorithm and lay down some basic rules
in order to get some really astonishing results.
<br/>
If properly configured (to be explained later) the HPG can achieve audit-times in
the range of _time of traditional audit_/_n_, where _n_ = amount of nodes --
essentially, we can hope for near perfect distribution.


Keep these in mind:

* By _audit-time_ I mean the total scan time minus the initial crawl-time.
* By _near perfect_ I mean that things are tricky and although perfect distribution
may/can take place it currently is unfavorable to force it, you'll see -- this may change in future versions.

Anyways, back to the point...

**Rule #1** is that each node (and as a result each Instance) must have an
independent bandwidth allowance towards the target web application.
<br/>
The HPG works because it creates some sort of bandwidth aggregation
(i.e. it combines the resources of multiple nodes) so if the nodes share
the same resources then there's nothing to aggregate.

Now, you may object:
<br/>
_Yes, but bandwidth isn't the only resource consumed by the system, CPU and RAM
play a role too so even if 2 nodes share the same bandwidth it'd still behoove
us to configure them into a Grid._

That's true indeed but as the system stands right now you should never have an
issue with CPU or RAM usage as both will be relatively low (and if you do please [let me know](https://github.com/Zapotek/arachni/issues)).

However, in the future with JS execution and DOM audits (which can be pretty resource intensive)
the situation will be reconsidered.

Bottom-line, the HPG will automatically filter out nodes with the same provided Pipe-IDs and only
request instances from Dispatchers with different pipes.

## The Grid

Forget about Instances and scans and all that, this section will only discuss the Grid.<br/>
The Grid is....well, a grid; a geographically dispersed network of interconnected nodes
(doesn't really need to be geographically dispersed but it's a nice option now with the Cloud and all).

What we want to achieve is to have a number of nodes with knowledge of the location of all the other nodes (their peers).
Basically, we want all Dispatchers to know where are all the other Dispatchers and we want this to be as simple as possible to setup.

So these are the goals:

* All nodes must have an accurate peer list -- node arrivals and departures need to be accounted for, especially arrivals
* Each node must have its own copy of the peer list


The way this is achieved is by assigning a neighbour to each new node as it is fired-up.<br/>
Then, when the node starts up it announces itself to its neighbour and then grabs its neighbour's peer list.<br/>
At this stage it's time for the neighbour to announce the new node to all nodes in its peer list --
this propagation is delegated to the neighbour because it's considered trusted since it was already a member of the grid.

Now the Grid has reached convergence i.e. all nodes have equal knowledge, which is the prefered state.

In order for the peer list to be accurate the peers must be able to know if connectivity with a node that was part of the grid has been lost.<br/>
For security reasons, each node must take care of that on its own and it does it by pinging its peers at regular intervals.<br/>
Once a node has been marked as dead it's added to a zombie list which is also regularly pinged in hopes of a node coming back to life -- that's why it's called a _zombie list_.
The zombie list is also maintained by each node individually.

As you may have noticed, the design favors dead nodes in the peer-list rather than allowing nodes to be removed willy-nilly.<br/>
An invalid URL in the list is no big deal as the truth will eventually come to light and the situation will be remedied,
but for a node (that would have been useful) to be removed...now **that's** a problem.

(more to come...)
