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
issue with CPU or RAM usage as both will be relatively low (and if you do please [let me know](https://github.com/Arachni/arachni/issues)).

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

## Workload distribution

This section will show how the workload is distributed during an HP scan.
<br/>
In order for the relevant information to make sense you'll need to know how Arachni performs an audit, let's get to it.
<br/>
Each module is responsible for a single check and it's passed a _page_ object which represents (drumroll) a webpage.
The page object holds stuff like the HTTP response code, headers, body and parsed auditable elements (links, forms cookies and headers).
<br/>
This means that the quantum (and only, actually) entity a module can accept is a
page (even though what it really audits is elemenets and their inputs) and the
framework can be happy with either one or more pages.

This also means that what we are able to distribute is pages, not individual elements.

Unfortunately this forces us to be clever if we want to optimize distribution
because elements cannot cross pages as that would not be an accurate representation of the actual website structure.

So how do we make sure that the workload is fairly distributed?
<br/>
We take one of the biggest shortcommings of auditing (identical/redundant elements) and flip it on its ass.

Let's back up a few steps now to see what a naive distribution would look like, starting from accumulating the required workload.
<br/>
First of all, let's say that we have 2 Instances to work with.
The master Instance performs the initial crawl and records all the paths of the website i.e. a sitemap.
<br/>
A naive way of distributing the workload would be to split all discovered paths in 2 chunks and asign each chunk to each Instance.
<br/>
And to ensure that we don't waste time auditing the same stuff we would also
create a whitelist of element digests and assign it to each Instance so that Instance #2
wouldn't be able to audit an element that already exists in a page of the chunk of Instance #1.

That'd be cool, we'd have a reasonable performance gain and also avoid redundant audits.
<br/>
**But** we know that life isn't fair and that we're better than this...just
because we assigned an equal amount of pages to each Instance that doesn't mean
that the workload distribution is optimal or even fair becuase not all pages contain
the same amount of auditable elements.

What we need to do is prop up the chunks a bit and adjust the element whitelists.
<br/>
See, by calculating from **which** chunk to remove **which** redundant element
we can spread the elements out in a significantly smoother fashion.

**Tada!**
<br/>
We've just reached a pretty sweet ratio of complexity/effort/gain.

## Distributing plug-ins

Plug-ins are abstract by nature, that's why that component type was created in the first place.
<br/>
This makes it tricky to figure out how they should be spread out -- fortunately we can leave that decision to them.
<br/>
The framework needs to know just 2 things:

* Should a plug-in be distributed (i.e. be run by all Instances)?
* If so, how do we merge the results registered by all the different Instances?

Like I said, we can leave these up to each plug-ins individually.
Each plug-in responds to a class method called ```distributable?()``` (returns false by default)
and if it returns ```true``` then ditto.

Distributable plug-ins that have results to log must implement a class method ```merge()```
which accepts an array of results and returns a merged structure.

Simple enough really. :)
