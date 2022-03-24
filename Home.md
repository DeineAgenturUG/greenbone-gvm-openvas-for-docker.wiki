# Overview

Welcome to the greenbone-gvm-openvas-for-docker wiki!


[![Docker Pulls](https://badgen.net/docker/pulls/deineagenturug/gvm?icon=docker&label=pulls)](https://hub.docker.com/r/deineagenturug/gvm/)
[![Docker Stars](https://badgen.net/docker/stars/deineagenturug/gvm?icon=docker&label=stars)](https://hub.docker.com/r/deineagenturug/gvm/)
[![Docker Image Size](https://badgen.net/docker/size/deineagenturug/gvm/latest?icon=docker&label=image%20size:%20latest)](https://hub.docker.com/r/deineagenturug/gvm/)
[![Docker Image Size](https://badgen.net/docker/size/deineagenturug/gvm/latest-full?icon=docker&label=image%20size:%20latest-full)](https://hub.docker.com/r/deineagenturug/gvm/)
[![Docker Image Size](https://badgen.net/docker/size/deineagenturug/gvm/latest-data?icon=docker&label=image%20size:%20latest-data)](https://hub.docker.com/r/deineagenturug/gvm/)
[![Docker Image Size](https://badgen.net/docker/size/deineagenturug/gvm/latest-data-full?icon=docker&label=image%20size:%20latest-data-full)](https://hub.docker.com/r/deineagenturug/gvm/)
![Github stars](https://badgen.net/github/stars/DeineAgenturUG/greenbone-gvm-openvas-for-docker?icon=github&label=stars)
![Github forks](https://badgen.net/github/forks/DeineAgenturUG/greenbone-gvm-openvas-for-docker?icon=github&label=forks)
![Github issues](https://img.shields.io/github/issues/DeineAgenturUG/greenbone-gvm-openvas-for-docker)
![Github last-commit](https://img.shields.io/github/last-commit/DeineAgenturUG/greenbone-gvm-openvas-for-docker)

This docker image is based on Greenbone Vulnerability Management 21.4.0. This Docker image was developed to help steamline, cleanup, and improve reliability of the components of the Greenbone Vulnerability stack (Which includes OpenVAS).

This guide will explain how to deploy our greenbone/openvas container with the postgresql database accessible for third party database tools. This also assumes that you will use the remote openvas scanner for a distributed deploymenti (not required). This allows you control multiple lightweight openvas scanners over SSH with a single webUI. We have modified the way the remote scanner communicates to improve the security and ease of setup.


IF YOU SEE SOMETHING OUT OF DATE PLEASE CREATE A [ISSUE](https://github.com/Secure-Compliance-Solutions-LLC/gitbook/issues/new) OR FORK AND MAKE A PULL REQUEST.

# Table of contents

* [Overview](Home)
* [Installing Docker](Install_Docker)
* [GVM Docker Image](GVM_Image)
* [Docker Compose](Docker_Compose)
* [OpenVAS Scanner Image](OpenVAS_Image)
* [Environment Variables](Variables)
* [Build](Build)
* [FAQ](FAQ)
* [APK Build](APK_Build)

