# Installation instructions

## v0.4.2

Arachni will run in any *nix environment that satisfies the following dependencies:

* ruby1.9.3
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
* libcurl-devel (< 4.29.0)
* libcurl4 (< 4.29.0)
* libyaml-devel
* libyaml

**Per-platform instructions:**
* [Linux](#linux)
* [OSX](#osx)
* [*nix](#nix)
    * [Build scripts](#nix-build-scripts)
    * [Sourced based](#nix-source-based)
        * [Gem](#nix-gem)
        * [Source](#nix-source)

## <a id="linux" href="#linux">Linux</a>

Linux users can download the latest self-contained archive for their system from the
website's [download](http://arachni-scanner.com/latest#Linux) page.

## <a id="osx" href="#osx">Mac OSX</a>

OSX users can download the latest self-contained archive for their system from the
website's [download](http://arachni-scanner.com/latest#Mac-OSX) page.

## <a id="nix" href="#nix">*nix</a>

### <a id="nix-build-scripts" href="#nix-build-scripts">Build scripts</a>

You can use the project's [[ build-scripts | Development-environment]] to
automatically setup a self-contained environment which will include Arachni and
all its dependencies.

### <a id="nix-source-based" href="#nix-source-based">Source based</a>

<em>This is about installing the [Arachni Framework](https://github.com/Arachni/arachni)
only and does not include the [WebUI](https://github.com/Arachni/arachni-ui-web).</em>

To work with the source or install the Gem you'll need the dependencies listed at the top
of this page.

Please take into consideration that it is assumed that your system is suitably configured
and that you will run the test suite in order to ensure that Arachni operates properly under
your environment.
If you are not comfortable with the above, please try the [build script](#nix-build-scripts)
approach instead.

Users of Debian-based distributions can run the following to install them:

    sudo apt-get install build-essential libxml2-dev libxslt1-dev libcurl4-openssl-dev libsqlite3-dev libyaml-dev zlib1g-dev ruby1.9.1-dev ruby1.9.1


#### <a id="nix-gem" href="#nix-gem">Gem</a>

To install Arachni:

    gem install arachni # Use sudo if you get permission errors.

#### <a id="nix-source" href="#nix-source">Source</a>

If you want to clone the repository and work with the source code then you'll need to run the following to install all gem dependencies and Arachni:

    git clone git://github.com/Arachni/arachni.git
    cd arachni
    gem install bundler # Use sudo if you get permission errors.
    bundle install      # To resolve possible dev dependencies.
    rake install        # To install to PATH, use sudo if you get permission errors.
