The following are issues that you should be aware of when working with
Arachni.

1.  [Inactivity during HTTP response harvests](#inactivity)
2.  [False positives](#false_positives)
    1.  [Blind attacks](#blind_attacks)
    2.  [Pages with custom 404 (Not Found) pages / URL
        rewrite](#custom_404)

3.  [Arachni v0.1](#arachni_v0_1)

[Inactivity during HTTP response harvests](#inactivity)
-------------------------------------------------------

In rare occasions Arachni may stop responding during HTTP harvests.

If this happens it is probably due to the following reasons.
You may have:

* Stressed the framework beyond your system’s/bandwidth’s capabilities.
* Killed the web server under audit.
* Been caught by a DoS protection mechanism forcing the server to stop responding to protect itself.

Either case, you should lower the [HTTP request concurrency](https://github.com/Arachni/arachni/wiki/Command-line-user-interface#http-req-limit).

If the problem still persists you’re probably auditing a very slow web
server which is not a good idea since it will almost certainly interfere
with the accuracy of the scan results.

[False positives](#false_positives)
-----------------------------------

Arachni is pretty much false-positive-proof, however situations may
emerge where a vulnerability may appear as a false positive.\
Thankfully, 99% of the time it isn’t.

There are 2 cases you should keep an eye on.

### [Blind attacks](#blind_attacks)

Blind attacks mostly rely on timing/delay attacks, meaning that the
existence of a vulnerability is asserted based on the response time of a
particular request.\
Arachni will take steps to prevent false positives using throttling
techniques and even provide a notice in case of a suspected false
positive using high-level meta-analysis (by the MetaModules).\
However, suspected false positives will still be reported as they
usually mean that something is wrong on the server-side other than what
Arachni was initially looking for.

### [Pages with custom 404 (Not Found) pages / URL rewrite](#custom_404)

This mainly affects Recon modules that look for files and directories on
the server.\
Detection is trivial with websites that respond with a proper 404 HTTP
code when a file or directory does not exist.\
However, many websites nowadays use custom 404 pages and respond with a
200 (OK) HTTP code, making it hard to be sure whether an object really
exists.

Arachni uses an algorithm to detect custom 404 pages which rarely
fails.\
However, certain edge cases have been known to cause problems so there
may be rare occasions where the algorithm will fail so be aware.

#### Attention

Arachni may report that an object exists but when you try to asses the
situation manually you are presented with a custom 404, leading you to
believe that it was a false positive.

This is usually not so, for example:
* [http://drupal.org/cgi-bin](http://drupal.org/cgi-bin)
* [http://drupal.org/cgi-bin/](http://drupal.org/cgi-bin/)

So make sure that a false positive actually **is** a false positive
before [reporting](http://github.com/Arachni/arachni/issues) it.

[Arachni v0.1](#arachni_v0_1)
-----------------------------

There was an unforseen bug with Arachni v0.1 causing it to mis-configure
its paths due to dashes (“-”) in the folder name, as created by GitHub’s
“Download” page.

If you downloaded Arachni v0.1 you should delete it and checkout the
latest copy from the repository or download a newer version/tag.
