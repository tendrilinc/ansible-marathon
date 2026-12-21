ansible-marathon
=============
[![Build Status](https://travis-ci.org/AnsibleShipyard/ansible-marathon.svg?branch=master)](https://travis-ci.org/AnsibleShipyard/ansible-marathon)

Marathon role for Ansible with optional HAProxy configuration support. Marathon is installed with HA mode activated [(see command line options)](https://github.com/mesosphere/marathon#command-line-options).

## Requirements

* Ansible-Java, or Java installed on the host machine
* HAProxy installed for HAProxy support. 

## Role Variables

See ```defaults/main.yml``` for a full list. The most important settings are:

* ```zookeeper_hostnames: "localhost:2181"``` The path to Zookeeper which Marathon can use to find the Mesos masters and use as a state store.
* ```mesos_zookeeper_path: "/mesos"``` The path to Mesos in the Zookeeper cluster
* ```marathon_zookeeper_path: "/marathon"``` The path to Marathon in the Zookeeper cluster 
* ```marathon_http_credentials: ""``` Marathon API credentials (`user:password`), passed to Marathon as `MESOSPHERE_HTTP_CREDENTIALS` in its environment, never as a command-line flag: an `env` line in the Upstart job `/etc/init/marathon.conf` or, under systemd, `/etc/sysconfig/marathon` (both root, mode 0600). Supply it from a vaulted variable; it must not contain double quotes, backslashes or line breaks. A leftover `/etc/marathon/conf/http_credentials` flag file is removed.
* ```marathon_http_address: ""``` Address the Marathon HTTP listener binds to (e.g. `127.0.0.1`). The play fails unless `marathon_http_credentials` is set or this is `127.0.0.1`, `::1` or `localhost`. Loopback only suits a single master: HA masters proxy API calls to the leader, so use credentials and TLS there.
* ```marathon_ssl_keystore_path: ""``` Path of a JKS keystore already on each master (the role makes it root-only, mode 0600). Setting it serves the API over HTTPS only on ```marathon_https_port``` (default `8443`, all interfaces), turns plain HTTP off, and makes masters forward to the leader over HTTPS. Needs Marathon 0.9.0 or later and ```marathon_http_credentials```. The certificate must be valid for ```marathon_hostname```. Masters trust the certificates in their own keystore when forwarding to the leader, and the HAProxy job verifies against the system CA store.
* ```marathon_ssl_keystore_password: ""``` Keystore password, from a vaulted variable (no whitespace, quotes or backslashes). It is passed to Marathon in its environment from root-only files, not on its command line.
* ```marathon_allow_cleartext_credentials: false``` The play fails when ```marathon_http_credentials``` is set, TLS is off and the listener is not loopback, because every API request (and each relay to the leader) would carry the credentials in cleartext. Set this to `true` only if the network between clients and masters, and between masters, is trusted.
* ```haproxy_script_location: "/usr/local/bin"``` The path to install the haproxy configuration script. If this is an empty string ```""``` haproxy configuration will be disabled.

## HAProxy Support

A cron job is configured to run the haproxy_dns_cfg script which will query the marathon api for applications and setup the appropriate frontend (listening on port 80) with backends for each application. HAProxy will look for a hostname prefixed with the application name and route to that backend. Using this technique you can wildcard a dns host to all your masters (say, *.example.com) and an application you launch (say, "myapp") will be available at myapp.example.com.

This can be disabled by setting the haproxy_script_location to an emptry string ```""```. It will only be installed if HAProxy is present.
