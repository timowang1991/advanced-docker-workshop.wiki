# Prerequisite

```shell
$ cd lab1/
$ docker compose up
```

# Docker Network Commands

```shell
$ docker network ls

NETWORK ID     NAME                DRIVER    SCOPE
d06efbd2677e   bridge              bridge    local
567b9d1cb195   host                host      local
10622ea4b084   none                null      local
dc0d3ec09d90   lab1_default        bridge    local
```

```
$ docker network inspect lab1_default

[
    {
        "Name": "lab1_default",
        "Id": "dc0d3ec09d905fdbac6bb9b0ffb9cd0f0773a66611fd7552e94accf039b3e26a",
        "Created": "2022-12-02T09:15:20.950191735Z",
        "Scope": "local",
        "Driver": "bridge",
        "EnableIPv6": false,
        "IPAM": {
            "Driver": "default",
            "Options": null,
            "Config": [
                {
                    "Subnet": "172.20.0.0/16",
                    "Gateway": "172.20.0.1"
                }
            ]
        },
        "Internal": false,
        "Attachable": false,
        "Ingress": false,
        "ConfigFrom": {
            "Network": ""
        },
        "ConfigOnly": false,
        "Containers": {
            "01099900738cdf98350ebc0b993c3785db849303d33a01fbb4572ea72e524a7e": {
                "Name": "todo-sql",
                "EndpointID": "bdce5c691d5665106c46d582453ec7d9a65c2897b9d9ab061acba761c84f43aa",
                "MacAddress": "02:42:ac:14:00:02",
                "IPv4Address": "172.20.0.2/16",
                "IPv6Address": ""
            },
            "256a590c4f750386241164e6afb10fec67cb410da4f73022423b46810fe4c63b": {
                "Name": "todo-web",
                "EndpointID": "1aa442938d7f66f902d69c2819df63f3975ff1580366227157937e8f1b28a651",
                "MacAddress": "02:42:ac:14:00:04",
                "IPv4Address": "172.20.0.4/16",
                "IPv6Address": ""
            },
            "5f370898eba4bef9f5f7643c97af6314b249d927a080bfdf4214f10fda9365a3": {
                "Name": "todo-server",
                "EndpointID": "feef95f68332ead8fe84b8b3e628c6fdf3a0504b3213898b53374b0b3a57e0f9",
                "MacAddress": "02:42:ac:14:00:03",
                "IPv4Address": "172.20.0.3/16",
                "IPv6Address": ""
            }
        },
        "Options": {},
        "Labels": {
            "com.docker.compose.network": "default",
            "com.docker.compose.project": "lab1",
            "com.docker.compose.version": "2.11.2"
        }
    }
]
```

* enter `todo-web` container
```
$ docker exec -it todo-web sh

$ apk add curl

$ curl http://todo-server:3001/1

$ nslookup todo-server

Server:         127.0.0.11
Address:        127.0.0.11:53

Non-authoritative answer:

Non-authoritative answer:
Name:   todo-server
Address: 172.20.0.2
```

## Linux only
```
$ ip addr show

1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever

4: docker0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default
    link/ether 02:42:8e:db:4b:0e brd ff:ff:ff:ff:ff:ff
    inet 172.17.0.1/16 brd 172.17.255.255 scope global docker0
       valid_lft forever preferred_lft forever
    inet6 fe80::42:8eff:fedb:4b0e/64 scope link
       valid_lft forever preferred_lft forever

21: br-dc0d3ec09d90: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default
    link/ether 02:42:71:c4:b3:0d brd ff:ff:ff:ff:ff:ff
    inet 172.20.0.1/16 brd 172.20.255.255 scope global br-dc0d3ec09d90
       valid_lft forever preferred_lft forever
    inet6 fe80::42:71ff:fec4:b30d/64 scope link
       valid_lft forever preferred_lft forever
```