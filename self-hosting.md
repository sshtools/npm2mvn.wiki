# Self Hosting

This page describes how to install and configure your own Npm2Mvn proxy. The server is very lightweight, simple to configure, and may be used in a variety of situations. You may run your own local proxy for you own projects. You could run one on your company network, or even on the public internet.

## Download

Get an installer for your operating system from the [Releases](https://github.com/sshtools/npm2mvn/releases) page.

_Note, the releases page will only contain major versions. You should also use the built-in updater to get access to point releases or developer builds. See [Updating](#updating) below._

## Installation

For all operating systems, you simple run the installer as you would any other application. For example, on Windows, just double click the downloaded installer and follow the prompts.

The installer can also be run from the command line, e.g. on a remote server over SSH, and supports a number of options. 

```
-q  Run the installer in unattended node. 
-c  Run the installer in console mode.
```

When installation is complete, a new system service will be running listening on port 9080. To test the server, point you browser to http://localhost:9080. The service will also be configured to start on boot.

## Configuration

## Maintenance

### The Cache 

TODO

### Updating

TODO

## Logging

TODO

