# Overview

Welcome to the greenbone-gvm-openvas-for-docker wiki!


[![Docker Pulls](https://badgen.net/docker/pulls/deineagenturug/gvm?icon=docker&label=pulls)](https://hub.docker.com/r/deineagenturug/gvm/)
[![Docker Stars](https://badgen.net/docker/stars/deineagenturug/gvm?icon=docker&label=stars)](https://hub.docker.com/r/deineagenturug/gvm/)
![Github stars](https://badgen.net/github/stars/DeineAgenturUG/greenbone-gvm-openvas-for-docker?icon=github&label=stars)
![Github forks](https://badgen.net/github/forks/DeineAgenturUG/greenbone-gvm-openvas-for-docker?icon=github&label=forks)
![Github issues](https://img.shields.io/github/issues/DeineAgenturUG/greenbone-gvm-openvas-for-docker)
![Github last-commit](https://img.shields.io/github/last-commit/DeineAgenturUG/greenbone-gvm-openvas-for-docker)

This docker image is based on Greenbone Vulnerability Management 21.4.0. This Docker image was developed to help steamline, cleanup, and improve reliability of the components of the Greenbone Vulnerability stack (Which includes OpenVAS).

This guide will explain how to deploy our greenbone/openvas container with the postgresql database accessible for third party database tools. This also assumes that you will use the remote openvas scanner for a distributed deploymenti (not required). This allows you control multiple lightweight openvas scanners over SSH with a single webUI. We have modified the way the remote scanner communicates to improve the security and ease of setup.

|Image|Description|
|-----|-----------|
|`deineagenturug/gvm:latest`<br />[![Docker Image Size](https://badgen.net/docker/size/deineagenturug/gvm/latest?icon=docker&label=size)](https://hub.docker.com/r/deineagenturug/gvm/)|Basic Image without PDF and Data (this will first Initialized on start) - normal usage with `-v <volume>:/opt/database ...`|
|`deineagenturug/gvm:latest-full`<br />[![Docker Image Size](https://badgen.net/docker/size/deineagenturug/gvm/latest-full?icon=docker&label=size)](https://hub.docker.com/r/deineagenturug/gvm/)|Basic Image with PDF support and Data (this will first Initialized on start) - normal usage with `-v <volume>:/opt/database ...`|
|`deineagenturug/gvm:latest-data`<br />[![Docker Image Size](https://badgen.net/docker/size/deineagenturug/gvm/latest-data?icon=docker&label=size)](https://hub.docker.com/r/deineagenturug/gvm/)|Image without PDF but with Data initialized - normal usage **WITHOUT** `-v <volume>:/opt/database ...`|
|`deineagenturug/gvm:latest-data-full`<br />[![Docker Image Size](https://badgen.net/docker/size/deineagenturug/gvm/latest-data-full?icon=docker&label=size)](https://hub.docker.com/r/deineagenturug/gvm/)|Image with PDF and Data initialized - normal usage **WITHOUT** `-v <volume>:/opt/database ...`|
|`deineagenturug/openvas-scanner:latest`<br />[![Docker Image Size](https://badgen.net/docker/size/deineagenturug/openvas-scanner/latest?icon=docker&label=size)](https://hub.docker.com/r/deineagenturug/openvas-scanner/)|Image as Standalone Scanner for usage i.e. in DMZ|


IF YOU SEE SOMETHING OUT OF DATE PLEASE CREATE AN [ISSUE](https://github.com/DeineAgenturUG/greenbone-gvm-openvas-for-docker/issues/new) WITH TITLE PREFIX `WIKI:`.

# Table of contents

* [Overview](Home)
* [GVM Docker Image](GVM-Image)
* [Upgrade Postgresql to version 13](Database-upgrade-from-version-below-Postgresql-13)
* [Docker Compose](Docker-Compose)
* [OpenVAS Scanner Image](OpenVAS-Image)
* [Environment Variables](Variables)
* [Build](Build)
* [FAQ](FAQ)
* [APK Build](APK-Build)

