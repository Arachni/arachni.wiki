Arachni will run in any *nix environment (including Cygwin for Windows users) that has Ruby 1.9.2 (or later) -- including the source/dev package -- and a few system dependencies.

These dependencies are:

* libsqlite3-devel
* libsql3.0
* libffi4
* gcc4
* gcc4-core
* gcc4-g++
* libxml2-devel
* make
* openssl-devel
* pkg-config
* libxslt
* libxslt-devel
* libopenssl098
* libxml2
* libmpfr4
* libcurl-devel
* libcurl4

_There's a good chance that you've already got these installed are they are required by a large number of software._

As for Ruby, the prefered ways to install it is by either using [RVM](http://rvm.beginrescueend.com/) or
by downloading and compiling the source code for [Ruby](http://www.ruby-lang.org/en/downloads/) manually.

**Packages per platform:**

* *nix
    * Gem
    * Source
* Linux
    * Self-contained CDE package
    * Auto-deploy WebUI add-on
* Windows -- under Cygwin
   * Pre-configured installation
   * Manual installation

## *nix

### Gem

To install Arachni:

    gem install arachni

### Source

If you want to clone the repository and work with the source code then you'll need to run the following to install all gem dependencies and Arachni:

    git clone git://github.com/Zapotek/arachni.git
    cd arachni
    rake install

## Linux

Linux users enjoy the privilege of a CDE package which is a compressed archive and contains a full preconfigured Linux environment in the form of a sandbox.

### Self-contained CDE package

CDE packages are self contained and thus alleviate the need for Ruby and other dependencies to be installed.<br/>
You can download the latest CDE package from the [download](https://github.com/Zapotek/arachni/downloads) page and escape the dependency hell.<br/>

Please keep in mind that CDE is a sandbox and as far as Arachni knows
the filesystem's root directory ("/") is "cde-package/cde-root/".

Thus, if you want to use any feature that expects a filepath, put the file under
"cde-package/cde-root/" and specify the path as "/filename".

This also means that all reports will be saved under "cde-package/cde-root/".

### Auto-deploy WebUI add-on

Linux users also enjoy a WebUI add-on which allows them to automatically setup and start a Dispatcher on remote SSH enabled hosts.

This add-on deploys a stripped out CDE package that contains just enough code to run the Dispatcher.<br/>
In case you find this stripped out version useful, that package is available for [download](https://github.com/Zapotek/arachni/downloads) --
you'll be able to spot it by name.

## Windows -- under Cygwin

Regardless of how you choose to setup Cygwin and install Arachni I'd like to stress out that this is an one-off thing.<br/>
Once you have Cygwin running you can then update Arachni just like you would under any other \*nix system:

    gem install arachni

Moreover, the Cygwin package includes full dev (Git, Ruby 1.9.3, relevant compilers) dependencies so you can be on the cutting-edge
by checking out the latest source code from the repo and installing it -- see above for instructions.

### Pre-configured installation

All you need to do is [download the latest self-extracting archive](http://downloads.segfault.gr/arachni/),
select a directory for it, open it up and then execute the <em>Cygwin</em> batch file.<br/>
You will then be presented with a Bash shell, after that you'll be able to use Arachni as if you were on a Linux system.

### Manual installation

_(This guide is based on [this](http://blog.astyran.sg/2011/10/experimental-arachni-on-cygwin-windows.html) article.)_

It is certainly possible to install Arachni under Cygwin for use in Windows environments albeit with a bit of effort.<br/>
The steps are simple enough but you'll have to keep yourself busy during the configuration and compilation of packages.

#### Step 1 -- Installing Cygwin

First of all, [download Cygwin's setup file](http://cygwin.com/setup.exe), open up a terminal, move to the directory of ```setup.exe``` and issue:

    setup.exe -q -R c:\cygwin -P libsqlite3-devel,libsql3_0,libffi4,gcc4,gcc4-core,gcc4-g++,libxml2-devel,make,openssl-devel,pkg-config,git,nano,libxslt,libxslt-devel,libopenssl098,tcltk,libxml2,libmpfr4,libcurl-devel,libcurl,bash,mintty,wget

Choose your prefered download mirror and the directory in which to save the
downloaded packages for future reference, click next during package selection and wait for the setup to finish. <br/>
Once you've got all that sorted, open up the Cygwin shell and...

#### Step 2 -- Installing Ruby dependencies

**...install _libffi_:**

    cd
    git clone git://github.com/atgreen/libffi.git
    cd libffi
    ./configure --prefix=/usr && make && make install-libLTLIBRARIES

**...install _libyaml_:**

Download the latest version from [http://pyyaml.org/wiki/LibYAML](http://pyyaml.org/wiki/LibYAML) (currently 0.1.4).

    cd
    wget http://pyyaml.org/download/libyaml/yaml-0.1.4.tar.gz
    tar -xvf yaml-0.1.4.tar.gz
    cd yaml-0.1.4
    ./configure --prefix=/usr && make && make install

#### Step 3 -- Installing Ruby

    cd
    wget http://ftp.ruby-lang.org/pub/ruby/1.9/ruby-1.9.3-p0.tar.gz
    tar -xvf ruby-1.9.3-p0.tar.gz
    cd ruby-1.9.3-p0
    ./configure --prefix=/usr && make && make install
    find /usr/ -iname '*.so' > /tmp/local.so.lst

Quit Cygwin, run ```C:\cygwin\bin\ash.exe``` and enter the following commands:

    /bin/rebaseal
    /bin/rebaseall -T /tmp/local.so.lst
    exit

Then, re-open the Cygshell and continue:

    gem update --system
    gem install rake-compiler

#### Step 4 -- Taking care of Cygwin related edge cases

An Arachni dependency (sys-proctable) doesn't resolve itself properly during installation so you'll need to install it manually:

    cd
    git clone git://github.com/djberg96/sys-proctable.git
    cd sys-proctable
    rake install
    gem build sys-proctable.gemspec
    gem install sys-proctable-0.9.1-x86-cygwin.gem

#### Step 5 -- Installing Arachni

    gem install arachni

And you're good to go. :)
