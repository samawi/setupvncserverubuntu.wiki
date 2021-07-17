Welcome to the setupvncserverubuntu wiki!

## Setting up Headless Ubuntu server: VNC / zsh

* [Installing remoteit on Ubuntu PCs running Intel or AMD CPUs (must!)](https://support.remote.it/hc/en-us/articles/360046493051-Installing-remoteit-on-Ubuntu-PCs-running-Intel-or-AMD-CPUs)
* [Setting up VNC server on Ubuntu 20.04 (recommended)](https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-vnc-on-ubuntu-20-04)
* [How to Set up SSH Tunneling (Port Forwarding)](https://linuxize.com/post/how-to-setup-ssh-tunneling/)
* [Customize your terminal (Oh My Zsh) on Ubuntu 20.04 LTS](https://caffeinedev.medium.com/customize-your-terminal-oh-my-zsh-on-ubuntu-18-04-lts-a9b11b63f2)
* [iTerm2 + zsh + oh-my-zsh The Most Power Full Terminal on macOS (2021 Guide + macOS Big Sur)](https://chamikakasun.medium.com/iterm2-zsh-oh-my-zsh-the-most-power-full-terminal-on-macos-2021-guide-macos-big-sur-5bb498976dc9)
* [How to Install the Desktop Components (GUI) on an Ubuntu Server (optional)](https://www.linuxtrainingacademy.com/install-desktop-on-ubuntu-server/)
* [How to Install a Desktop (GUI) on an Ubuntu Server (optional)](https://phoenixnap.com/kb/how-to-install-a-gui-on-ubuntu)

## Setting Prometheus / Grafana using docker
* [MONITORING LINUX HOST METRICS WITH THE NODE EXPORTER](https://prometheus.io/docs/guides/node-exporter/)
* [Setup a Prometheus Node exporter on Ubuntu 18.04 Server for the Raspberry PI](https://back2basics.io/2020/04/setup-a-prometheus-node-exporter-on-ubuntu-18-04-server-for-the-raspberry-pi/)
* [How To Monitor Linux Servers Using Prometheus Node Exporter](https://devopscube.com/monitor-linux-servers-prometheus-node-exporter/)

**SNMP Generator**
* [SNMP Exporter Config Generator (using Docker)](https://github.com/prometheus/snmp_exporter/tree/main/generator#docker-users)
* Step:
1. create new directory (`mkdir snmp-generator`)
2. create mib directory (`mkdir mibs`)
3. copy your mibs into the `mibs` directory
4. create a file called `Dockerfile`:
```
FROM golang:latest

RUN apt-get update && \
    apt-get install -y libsnmp-dev p7zip-full unzip && \
    go install github.com/prometheus/snmp_exporter/generator@latest

WORKDIR "/opt"

ENTRYPOINT ["/go/bin/generator"]

ENV MIBDIRS mibs

CMD ["generate"]
```
5. Create the configuration file called `generator.yml` (the example below is for a Juniper switch):
```
modules:
  JUNOS-IF-AL-MIB:
    # walk: [sysUpTime, interfaces, ifXTable, 1.3.6.1.4.1.2636.3.1.13.1.7]
    walk: [1.3.6.1.2.1.31.1.1, 1.3.6.1.4.1.2636.3.4]
    version: 2
    max_repetitions: 25
    retries: 3
    timeout: 10s
    auth:
      community: public
    lookups:
      - source_indexes: [ifIndex]
        lookup: ifAlias
      - source_indexes: [ifIndex]
        lookup: ifDescr
      - source_indexes: [ifIndex]
        # Use OID to avoid conflict with Netscaler NS-ROOT-MIB.
        lookup: ifName
```
> Explanation of the generator.yml format can be found [here](https://github.com/prometheus/snmp_exporter/tree/main/generator#file-format)
6. When everything is in place, run:
```sh
docker build -t snmp-generator .
docker run -ti \
  -v "${PWD}:/opt/" \
  snmp-generator generate
```
> Note: next time when you change `generator.yml` or add new mibs, just run:
```sh
docker run -ti -v "${PWD}:/opt/" snmp-generator generate
```
