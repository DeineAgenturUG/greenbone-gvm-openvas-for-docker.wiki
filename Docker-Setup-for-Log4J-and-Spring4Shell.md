# What is need to setup the docker container/docker compose for scanning the log4j or spring4shell vulnerabilities? 

* Use `hostname` (docker: `-h` or `--hostname`) and `domainname` (docker: `--domainname`) for your container. 
  * this prevents the error that sounds like `Could not get bpf`
* Use a network mode of `host`, `ipvlan` or `macvlan` to get an IP address that is able to listen to all ports, that the container open
  * this is in bridge mode not possible
  * IP addresses should in the range of your network
  * you can use additional networks on your container (like the bridge)
  * ⚠️ you will not able to connect between the HOST and CONTAINER - a limitation for the `ipvlan` and `macvlan`
  * think about docker plugins that allows you to use a DHCP Server to get the IP
* Container should use `--privileged` or `--add-caps NET_ADMIN` and `--add-caps NET_RAW` (not full sure if this is all which will need)
* Container Security-Opt `--security-opt seccomp=unconfined --security-opt apparmor=unconfined`
* There should some commands with additional rights:
   ```shell
   # used from https://community.greenbone.net/t/ospd-openvas-dont-have-permission-to-capture-on-that-device/4564/39
   groupadd pcap
   usermod -a -G pcap gvm
   chgrp pcap /usr/bin/tcpdump
   chmod 750 /usr/bin/tcpdump
   sudo setcap cap_net_raw,cap_net_admin=eip /usr/bin/tcpdump
   sudo setcap cap_net_raw,cap_net_admin=eip /usr/bin/wmic
   sudo setcap cap_net_raw,cap_net_admin=eip /usr/bin/winexe
   sudo setcap cap_net_raw,cap_net_admin=eip /usr/bin/openvas-nasl
   sudo setcap cap_net_raw,cap_net_admin=eip /usr/bin/openvas-nasl-lint
   sudo setcap cap_net_raw,cap_net_admin=eip /usr/local/bin/ospd-openvas
   ```

This information are for both the `gvm` and `openvas-scanner` image - and already included.

ℹ️ All here collected information are without warranty of correctness. They at least working for me. If you have more details, hints, found things are wrong or have more know legend please feel free to share it with us and open an issue with a Title that is starting with `WIKI:`