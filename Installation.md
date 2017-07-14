Installation
============

`vca-cli` requires Python.


Ubuntu:
-------

The following instructions have been tested with Ubuntu 16.04:

``` shell
    $ sudo apt-get install python-pip build-essential libssl-dev libffi-dev python-dev

    $ pip install --user vca-cli
```

macOS:
------

On macOS, open a Terminal and enter the commands listed below (skip those that refer to a component already installed on your mac):

Install `Xcode Command Line Tools`:

``` shell
    $ xcode-select --install
```

Press `Install` and accept the license terms.

Install `pip`:

``` shell
    $ sudo easy_install pip
```

Install `vca-cli`

``` shell
    $ pip install --user vca-cli
```

Verify Installation:
--------------------

Display the version installed:

``` shell
    $ vcd --version

    vca-cli version 14 (pyvcloud: 14)
```

Installation with virtualenv:
-----------------------------

It is also possible to install `vca-cli` in a [virtualenv](http://docs.python-guide.org/en/latest/dev/virtualenvs/).

Upgrade:
--------

To upgrade an existing `vca-cli` install, just run:

``` shell
    $ pip install --user vca-cli --upgrade
```

Pre-releases:
-------------

The commands described above install the current stable version of `vca-cli`. To install a pre-release version, enter:

``` shell
    $ pip install --user vca-cli --pre
```

And to upgrade a pre-release:

``` shell
    $ pip install vca-cli --pre --upgrade
```

Installation from the current development version in GitHub:

``` shell
    $ pip install --user git+https://github.com/vmware/vca-cli.git
```
