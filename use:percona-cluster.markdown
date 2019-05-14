## Contents

1. <a href="#introduction">Introduction</a>
1. <a name="#installation">Installation</a>
1. <a name="#configuration">Configuration</a>
1. <a name="#bootstrap">Bootstrap</a>
1. <a name="#configure-second-node">Configure Second Node</a>
1. <a name="#configure-third-node">Configure Third Node</a>
1. <a name="#restart-bootrap-host">Restart Bootstrap Host</a>
1. <a name="#testing">Testing</a>

<a name="introduction"/>

## Introduction

This document describes how to set up a replicating Percona MySQL cluster
across 3 hosts.  Percona use the Galera replication plugin to ensure
consistency across a cluster.

<a name="installation"/>

## Installation

For this example we will create 3 hosts, all running the minimal-64-lts 18.4.0
image (c2c31b00-1d60-11e9-9a77-ff9f06554b0f).

| Hostname |   IP Address |
|---------:|-------------:|
|      db0 | 192.168.1.10 |
|      db1 | 192.168.1.11 |
|      db2 | 192.168.1.12 |

After provisioning, the percona-cluster package is installed on each of them:

```console
$ pkgin -y install percona-cluster
```

<a name="configuration"/>

## Configuration

Before starting the service we need to configure `/opt/local/etc/my.cnf`.  Edit 
that file and change the "Cluster settings" section to:

```conf
# Cluster settings
wsrep_provider=/opt/local/lib/mysql/plugin/libgalera_smm.so
wsrep_cluster_address=gcomm://192.168.1.10,192.168.1.11,192.168.1.12
innodb_autoinc_lock_mode=2
wsrep_cluster_name=test-cluster
wsrep_sst_method=xtrabackup-v2
wsrep_sst_auth="sstuser:passw0rd"
pxc_strict_mode=ENFORCING

# These two need to match the host they are running on.
wsrep_node_name=db0
wsrep_node_address=192.168.1.10
```

Note the final two variables are specific to the host, so ensure db1 uses "db1"
and "192.168.1.11" and so on.  You may also want to pick a more secure
`wsrep_sst_auth` password and a more appropriate `wsrep_cluster_name`.

<a name="bootstrap"/>

## Bootstrap

One of the hosts needs to initially be configured for bootstrap, this sets the
cluster address to `gcomm://` and allows other hosts to be initialized.  We
will choose db0 for this task.

```console
db0$ /opt/local/lib/svc/method/mysqld bootstrap
```

We can check that it is initially up and running.

```console
db0$ mysql -uroot

mysql> show status like 'wsrep_local_state%';
+---------------------------+--------------------------------------+
| Variable_name             | Value                                |
+---------------------------+--------------------------------------+
| wsrep_local_state_uuid    | 918268b2-7623-11e9-929b-02558b1635c1 |
| wsrep_local_state         | 4                                    |
| wsrep_local_state_comment | Synced                               |
+---------------------------+--------------------------------------+

mysql> show status like 'wsrep_cluster%';
+--------------------------+--------------------------------------+
| Variable_name            | Value                                |
+--------------------------+--------------------------------------+
| wsrep_cluster_weight     | 1                                    |
| wsrep_cluster_conf_id    | 1                                    |
| wsrep_cluster_size       | 1                                    |
| wsrep_cluster_state_uuid | 918268b2-7623-11e9-929b-02558b1635c1 |
| wsrep_cluster_status     | Primary                              |
+--------------------------+--------------------------------------+
```

Prior to starting the service on the other hosts we need to configure the
sstuser.

```console
mysql> CREATE USER 'sstuser'@'localhost' IDENTIFIED BY 'passw0rd';
mysql> GRANT PROCESS, RELOAD, LOCK TABLES, REPLICATION CLIENT
             ON *.* TO 'sstuser'@'localhost';
mysql> FLUSH PRIVILEGES;
```

<a name="configure-second-node"/>

## Configure Second Node

Now we can start the Percona service as normal on db1:

```console
db1$ svcadm enable percona
```

Tailing the error log should show things happening, and eventually showing the
cluster is now ready.

```console
db1$ tail -f /var/log/mysql/error.log
...
2019-05-14T08:52:22.220926Z 0 [Note] WSREP: New COMPONENT: primary = yes, bootstrap = no, my_idx = 1, memb_num = 2
...
2019-05-14T08:52:22.225881Z 2 [Note] WSREP: State transfer required:
        Group state: 918268b2-7623-11e9-929b-02558b1635c1:3
        Local state: 00000000-0000-0000-0000-000000000000:-1
...
2019-05-14T08:52:40.268626Z WSREP_SST: [INFO] Proceeding with SST.........
2019-05-14T08:52:40.485046Z WSREP_SST: [INFO] ............Waiting for SST streaming to complete!
2019-05-14T08:52:57.100604Z 0 [Note] WSREP: 0.0 (db0): State transfer to 1.0 (db1) complete.
2019-05-14T08:52:57.100809Z 0 [Note] WSREP: Member 0.0 (db0) synced with group.
...
Version: '5.7.25-28-log'  socket: '/tmp/mysql.sock'  port: 3306  , wsrep_31.35
2019-05-14T08:53:15.067491Z 0 [Note] WSREP: 1.0 (db1): State transfer from 0.0 (db0) complete.
2019-05-14T08:53:15.067824Z 0 [Note] WSREP: SST leaving flow control
2019-05-14T08:53:15.068026Z 0 [Note] WSREP: Shifting JOINER -> JOINED (TO: 3)
2019-05-14T08:53:15.068950Z 0 [Note] WSREP: Member 1.0 (db1) synced with group.
2019-05-14T08:53:15.069238Z 0 [Note] WSREP: Shifting JOINED -> SYNCED (TO: 3)
2019-05-14T08:53:15.069483Z 2 [Note] WSREP: Synchronized with group, ready for connections
2019-05-14T08:53:15.069702Z 2 [Note] WSREP: Setting wsrep_ready to true
```

We can check this matches on the bootstrap host:

```console
mysql> show status like 'wsrep_cluster%';
+--------------------------+--------------------------------------+
| Variable_name            | Value                                |
+--------------------------+--------------------------------------+
| wsrep_cluster_weight     | 2                                    |
| wsrep_cluster_conf_id    | 2                                    |
| wsrep_cluster_size       | 2                                    |
| wsrep_cluster_state_uuid | 918268b2-7623-11e9-929b-02558b1635c1 |
| wsrep_cluster_status     | Primary                              |
+--------------------------+--------------------------------------+
```

<a name="configure-third-node"/>

## Configure Third Node

Finally we can start up the third node:

```console
db1$ svcadm enable percona
```

and eventually this should show up as synced.

```console
mysql> show status like 'wsrep_cluster%';
+--------------------------+--------------------------------------+
| Variable_name            | Value                                |
+--------------------------+--------------------------------------+
| wsrep_cluster_weight     | 3                                    |
| wsrep_cluster_conf_id    | 3                                    |
| wsrep_cluster_size       | 3                                    |
| wsrep_cluster_state_uuid | 918268b2-7623-11e9-929b-02558b1635c1 |
| wsrep_cluster_status     | Primary                              |
+--------------------------+--------------------------------------+
```

<a name="restart-bootrap-host"/>

## Restart Bootstrap Host

Now that the cluster is bootstrapped we can restart the mysqld on db0 into
normal operation.

```console
db0$ /opt/local/lib/svc/method/mysqld stop
```

Wait for mysqld to stop, and then enable the main service.  You may wish to
again look at `show status` and the error logs on the other hosts to verify
that the host is taken out of the cluster and then re-inserted.

```console
db0$ svcadm enable percona
```

<a name="testing"/>

## Testing

We can now test replication by performing database modifications across all
three nodes and ensuring that the changes show up across them all.

Create a database on db0:

```console
mysql@db0> CREATE DATABASE test;
```

Create a table on db1:

```console
mysql@db1> USE test;
mysql@db1> CREATE TABLE example (node_id INTEGER PRIMARY KEY,
                                 node_name VARCHAR(30));
```

Insert data on db2:

```console
mysql@db2> INSERT INTO test.example VALUES (2, 'db2');
```

Verify it shows up on db0:

```console
mysql@db0> SELECT * FROM test.example;
+---------+-----------+
| node_id | node_name |
+---------+-----------+
|       2 | db2       |
+---------+-----------+
```

At this point we're happy that replication works ok when everything is fine,
but it's also worth testing what happens when things go wrong.  For this we
will simulate a network failure on a host, for example on db2, prior to writing
some data to the cluster on db1:

```console
db2$ ifconfig net0 down
```

```console
mysql@db1> INSERT INTO test.example VALUES (1, 'db1');
```

The view from db0 should be fine, but trying to access the cluster from db2
should result in failure:

```console
mysql@db0> SELECT * FROM test.example;
+---------+-----------+
| node_id | node_name |
+---------+-----------+
|       1 | db1       |
|       2 | db2       |
+---------+-----------+
```

```console
mysql@db2> SELECT * FROM test.example;
ERROR 1047 (08S01): WSREP has not yet prepared node for application use
```

Bringing the interface back up should initiate a replication event and after
a little while db2 should be back up and in sync:

```console
db2$ ifconfig net0 up
```

```console
mysql@db2> SELECT * FROM test.example;
+---------+-----------+
| node_id | node_name |
+---------+-----------+
|       1 | db1       |
|       2 | db2       |
+---------+-----------+
```

At this point we should be reasonably confident in the health of our cluster
and can begin to write data into it.
