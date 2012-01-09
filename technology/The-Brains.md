# The Brains

The primary job of webappsec scanners is to perform security tests (duh!).
Be it XSS, SQL Injection, Path Traversal or whatever...
This means that focus is (and should be) shifted to these tests or the entities that perform them -- _modules_ in Arachni.
<br/>
Makes perfect sense, right?
<br/>
Your job is to look for specific vulnerabilities so you should put all your efforts in these tests.

That's what most scanners do and that's what I were doing in the early days of Arachni.
Thing is, that's the perfect way to develop tunnel vision and when an issue that trascends
these checks appears you're left with not much to do.
So you do all you can, adjust the tests...and eventually make them hacky, dirty or even break them.

It's a great skill for a developer to think like a computer when developing algortihms or
trimming the fat from code but what we're talking about here is a cognitive issue.

When performing a time-delay attack it's not enough to know that it was succesful,
you also **have to know** how the server was behaving during the audit --
it may after all be a piece of crap and always take that long to response or you
happened to target a page which does heavy-weight processing and needs some extra time
to do its job or who knows....

A human wouldn't even have to think about it, you'd press refresh a couple of times
and the conclusion would have been instantly drawn.

Now imagine how different every-site you visit is and from your experience contemplate
how many of these little trick-situations may appear.

**That** is the **#1** challenge.

More than that, think how helpful it could be if you could not only identify and
sidestep these traps but use them to draw useful conclusions about a web application's
behavior and design.

Your brain can do that no problem and as we'll see down the line it's surprisingly
easy for a (well designed) scanner to do the same as well.

How do we get there though? How do we design this in a clean, abstract and extendable/modular way?
Well, quit thinking like a coder and break down how **you** as a human would reason in order to get to these conclusions.

First of all, you sure as hell wouldn't only use a single piece of information like most scanners do.
You wouldn't only pay attention to whether a taint landed in the body of the response but to every single thing that takes place
from the moment you press _submit_ until the DOM is ready and all JS has been executed.

**Hint #1**: There is a varying amount of possible types of data to take into
account so we need to be able to plug-in new logic as we see fit.

More that than, we not only need to see what/how everything else is doing while
a test is being performed but also the final big picture.

We need to see how everything came together, that way we'll be able to see if one
vulnerability leads to another -- that's a useful tidbit of information to posses.

This will also allow us to identify weird patterns and hint to the existence of any
weird webapp behavior that breaks any conceivable baseline -- at this point your brain
screams **_FALSE POSITIVES!_**.
<br/>
But alas, a system that puts all its eggs in its tests wouldn't be able to even
see that information, much less provide you with a useful insight.

**Hint #2**: Not only do we need to monitor the environment during the scan
but to also have access to the final scan results.

**Hint #3**: We need a way to make our conslucions known to the user and modify
the scan results or at least classify them in a useful manner.

Now how do we do that?
<br/>
**First of all**, we need to have a component type that can stay alive from
start to finish and have access to every (most) system resources and be able to log its results...
wait a minute we do have one of those!
<br/>
Plug-ins are abstract enough to allow this and powerfull enough to have access to everything.

**Secondly**, we need to add a hell of a lot of hooks, we need to know when HTTP responses
are received and be able to see them, we need to know when a module is being run,
when an issue is being logged, etc.
If we are to make informed decisions we need to have the information.

Both of these 2 base-requirements are simple enough to implement. :)

Once you've got that down you can add components that can actually reason.
You'll be able to add individual thought processes as plug-able entities --
sort of give the system a brain of its own.

How cool is that?
Everytime you notice a webapp behaving in a broken way and causing problems
you'll be able to transfer that insight to the system by way of a simple component.
<br/>
Just because the web is broken that doesn't mean that our system must be hacked to pieces
in order to cope with it.

Eventually, you'll manage to transfer your personal experience (and expertise) to
a piece of software.
<br/>
And the smartest the people who contribute are the smartest the system will be,
and you can't beat that.

**That** is Arachni's brain; simple, elegant, abstract, modular, [open to everyone](https://github.com/Zapotek/arachni/tree/experimental/plugins/defaults/metamodules).

**However**, there's a flip side to that coin.<br/>
If used incorrectly this sort of system could be utilised to compensate for stupidity.
Of course the security cheks must be the first place to try to fix and not cover up
incompetense by way of meta-analysis/meta-filtering.

Fortunately for Arachni, it's being ruled by an obsessive perfectionist so we shall have none of that. ;)

Now back to the point, you'll see these components refered to as 'metamodules',
which is now an obsolete term as the _metamodule_ component type has been removed in favor of plain-old
plug-ins as they are easier to manage and distribute across the [Grid](https://github.com/Zapotek/arachni/wiki/HPG).
<br/>
All plug-ins that perform any sort of _meta_ operation have the _meta_ tag and will reside
under the appropriate sub-directory under _[/plugins](https://github.com/Zapotek/arachni/tree/experimental/plugins)_.

All the meta-plugins will run silently in the backround like youu subconsious trying
to make sense out of what going on...
<br/>
They'll monitor:

* response times and throttle the bandwidth usage accordingly in order
to ensure that the scanner doesn't DoS the server and thus accidentally corrupt the scan results.
* vulnerable inputs and try to figure out if the web application
is missing a central point of sanitization and let you know if it has been badly designed.
* and remedy issues logged by modules that can be fooled by broken behavior (like bad custom 404 responses)
* issues that may require manual verification and flag the accordingly
* etc.

**But**, they will **never** remove a logged issue or alter the audit results,
only merely classify them in a helpful way in order to save you some time and allow you to make
report reviews easier/faster -- the ultimate decision will always fall on the pentester, as it should.

PS. In case you're wondering, _meta_ comes from the Greek _μετά_ (meta) literally meaning _after_ or _beyond_.<br/>
So an apt description of these plug-ins would be that they perform duties that go beyond the usual operations of scanners.
They move one step further and try to add some reasoning to the mix or you could
say that they perform analysis after all the information has been gathered so as
to have the whole picture -- some of them run during the scan too so the latter
description may not apply to all.
