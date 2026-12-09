# 8 Dec 2026, after an unplanned power outage (all nodes).

## etcd (master; last two empty columns trimmed)
+------------------------+------------------+---------+-----------------+---------+--------+-----------------------+--------+-----------+------------+-----------+------------+--------------------+--------+
|        ENDPOINT        |        ID        | VERSION | STORAGE VERSION | DB SIZE | IN USE | PERCENTAGE NOT IN USE | QUOTA  | IS LEADER | IS LEARNER | RAFT TERM | RAFT INDEX | RAFT APPLIED INDEX | ERRORS |
+------------------------+------------------+---------+-----------------+---------+--------+-----------------------+--------+-----------+------------+-----------+------------+--------------------+--------+
| https://127.0.0.1:2379 | e638a48b54bf415c |   3.6.6 |           3.6.0 |   22 MB |  11 MB |                   50% | 2.1 GB |      true |      false |        24 |    5864247 |            5864247 |        |
+------------------------+------------------+---------+-----------------+---------+--------+-----------------------+--------+-----------+------------+-----------+------------+--------------------+--------+

## Background scan of the first t1-signed after the restart (stale result)
  - message: 'failed to evaluate policy: failed to get imagedata: Get "https://ghcr.io/v2/":
      dial tcp: lookup ghcr.io: i/o timeout'
    policy: supply-chain-verify
    properties:
      process: background scan
    result: error
    rule: evaluation

## Pod resolv.conf after the DHCP domain change (no home.net)
search sc-test.svc.cluster.local svc.cluster.local cluster.local
nameserver 10.96.0.10
options ndots:5

## worker-3 host
$ nslookup ghcr.io 192.168.10.20
Server:         192.168.10.20
Address:        192.168.10.20#53
Non-authoritative answer:
Name:   ghcr.io
Address: 140.82.121.34
$ nslookup ghcr.io 10.96.0.10
Server:         10.96.0.10
Address:        10.96.0.10#53
Non-authoritative answer:
Name:   ghcr.io
Address: 140.82.121.34

## Pods pinned to each worker: nslookup ghcr.io 10.96.0.10 (condensed)
== worker-1  -> Name: ghcr.io  Address: 140.82.121.34
== worker-2  -> Name: ghcr.io  Address: 140.82.121.34
== worker-3  -> Name: ghcr.io  Address: 140.82.121.34

## CoreDNS
NAME                       READY   STATUS    RESTARTS      AGE    IP               NODE
coredns-7d764666f9-dqbkp   1/1     Running   1 (21m ago)   4d5h   172.16.226.112   worker-1
coredns-7d764666f9-s5tx5   1/1     Running   1 (21m ago)   4d5h   172.16.226.113   worker-1

## Node network state (summary of networkctl status on each node)
master   192.168.10.112  DHCP    search: home.arpa
worker-1 192.168.10.113  DHCP    search: home.arpa
worker-2 192.168.10.114  static  search: (none)
worker-3 192.168.10.115  static  search: (none)
