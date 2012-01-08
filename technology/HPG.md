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
<br/>
Keep these in mind:

* By _audit-time_ I mean the total scan time minus the initial crawl-time.
* By _near perfect_ I mean that things are tricky and although perfect distribution
may/can take place it currently is unfavorable to force it, you'll see -- this may change in future versions.

(more to come...)