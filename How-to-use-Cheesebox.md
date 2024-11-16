Cheesebox is a container manager for Distrobox that is meant to be simple and easy to use.
# Create a container
To list the distributions & the info of `create`, use:
```
cheesebox help create
```
It will output:
```
Create a new Distrobox container

Usage: cheesebox create <name> <distro>

Arguments:
  name    Name for the new container
  distro  Distribution image to use

Supported Distributions:
  ubuntu:latest, ubuntu:22.04, ubuntu:20.04
  fedora:latest, fedora:37
  debian:latest, debian:11
  archlinux:latest
  opensuse/tumbleweed:latest
  rockylinux:latest
  almalinux:latest

Example:
  cheesebox create dev-container ubuntu:latest
```
## Ubuntu
To create a Ubuntu container:
```
cheesebox create ubuntu ubuntu:latest
```
This will create a Ubuntu container with the latest version.