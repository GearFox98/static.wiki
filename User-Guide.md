# Static :zap: User Guide

## Table of content
[[Installation|User-Guide#installation]]  
[[Starting a new project|User-Guide#starting-a-new-project]]  
[[Using Static :zap:|User-Guide#using-static-zap]]  

## Installation
Static :zap: can be installed via `dpkg` on Debian-like systems using the deb package provided in the [release](https://github.com/GearFox98/static/releases) section.  
Alternatively you can clone the repository and place _static_ where you'd need it. There's no need to copy the whole folder to use the tool, _skel_ folder is the one containing the actual tool. If you'd like to install it, follow the next steps:

| Dependencies |
| ------------ |
| Python 3|

### Debian
For Debian and derivatives, you can use the deb package. Open your terminal and look for the directory you've placed the package, then run
```bash
# dpkg -i static_1.0-1_all.deb
```

### Other Linux
For any other Linux, clone the repository and copy the files to a desired location, for instance `/opt/static` or `/home/user/.local/bin`.  
Issue `chmod +x static-init` in the location you've copied the tool. Lastly, add the program to `PATH` variable.  

## Starting a new project
Assuming you installed Static in your distro, or set the `path` variable to it's location, you can start a new project by issuing `static-init <path>`  
The _path_ argument takes a location to start your new project. This will create a copy of the tool structure into the defined location.

## Using Static :zap:
