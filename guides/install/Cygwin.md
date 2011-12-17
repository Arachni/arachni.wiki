_(This guide is based on [this](http://blog.astyran.sg/2011/10/experimental-arachni-on-cygwin-windows.html) article.)_

It is certainly possible to install Arachni under Cygwin for use in Windows environments albeit with a bit of effort.<br/>
The steps are simple enough but you'll have to keep yourself busy during the configuration and compilation of packages.

**Please, do keep the following in mind:**

If you spot [weird errors](http://blog.astyran.sg/2011/10/experimental-arachni-on-cygwin-windows.html) at any point through the process, follow these steps:

* In your Cygwin shell
    * ```find /usr/ -iname '*.so' > /tmp/local.so.lst```
* Quit Cygwin
* Run ```C:\cygwin\bin\ash.exe``` and enter the following commands:
    * ```/bin/rebaseall```
    * ```/bin/rebaseall -T /tmp/local.so.lst```
* Exit ```ash```

# Step 1 -- Installing Cygwin

First of all, [install or upgrade Cygwin](http://cygwin.com/setup.exe) and don't forget to select the following during the package review stage:

* libsqlite3-devel
* libsql3_0
* doxygen
* libffi4
* gcc4
* gcc4-core
* gcc4-g++
* git
* libxml2-devel
* make
* openssl-devel
* pkg-config
* nano
* libxslt
* libxslt-devel
* libopenssl098
* tcltk
* libxml2
* libmpfr4
* libcurl-devel
* libcurl4

Once you've got all that sorted, open up the Cygwin shell and...

# Step 2 -- Installing Ruby dependencies

**...install _libffi_:**

    cd
    git clone git://github.com/atgreen/libffi.git
    cd libffi
    ./configure --prefix=/usr && make && make install-libLTLIBRARIES

**...install _libyaml_:**

Download the latest version from [http://pyyaml.org/wiki/LibYAML](http://pyyaml.org/wiki/LibYAML).

    cd
    tar -xvf yaml-0.1.4.tar.gz
    cd yaml-0.1.4
    ./configure --prefix=/usr && make && make install

# Step 3 -- Installing Ruby

    cd
    tar -xvf ruby-1.9.3-p0.tar.gz
    cd ruby-1.9.3-p0
    ./configure --prefix=/usr && make && make install
    gem update --system
    gem install rake-compiler

# Step 4 -- Taking care of Cygwin related edge cases

An Arachni dependency (sys-proctable) doesn't resolve itself properly during installation so you'll need to install it manually:

    cd
    git clone git://github.com/djberg96/sys-proctable.git
    cd sys-proctable
    gem build sys-proctable.gemspec
    gem install sys-proctable-0.9.1-x86-cygwin.gem

# Step 5 -- Installing Arachni

    gem install arachni

And you're good to go. :)
