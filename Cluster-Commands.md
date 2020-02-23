<img src="https://image.flaticon.com/icons/svg/2535/2535492.svg" width="100px" height="100px"/>


# Cluster Commands

The following are user-defined cluster command functions that will also facilitate communication across the cluster network. Many thanks to [Andrew's guide](https://dev.to/awwsmm/building-a-raspberry-pi-hadoop-spark-cluster-8b2) for coming up with these.

All of these `functions` are to be defined in each Pi's `~/.bashrc` file and note that some of these depend on having the IP addresses mapped to each hostname in the `/etc/hosts` file.

* [Back-up file ~/.bashrc](#back-up-file-bashrc)
* [nodes and workers](#nodes-and-workers)
* [master-cmd and cluster-cmd](#master-cmd-and-cluster-cmd)


## Back-up file `~/.bashrc`

Before we proceed, let's back up current `~/.bashrc` file in every Pi just in case
```cli
cp ~/.bashrc ~/.bashrc.bak
```

If you mess up the file, you can always revert back your changes using
```cli
cp ~/.bashrc.bak ~/.bashrc
source ~/.bashrc
```


## `nodes` and `workers`

Here we create two command functions:
* `nodes` to return the IP address and mapped hostname of each node in the cluster
* `workers` to return only the hostname of each worker in the cluster

Add the function(s) at the bottom of file `~/.bashrc`
```shell
# return the IP address and mapped hostname of each node in the cluster
function nodes {
  grep "master" /etc/hosts | awk '{print $0}' && \
  grep "worker" /etc/hosts | awk '{print $0}'
}

# return only the hostname of each worker in the cluster
function workers {
  grep "worker" /etc/hosts | awk '{print $2}'
}
```

Then source the file for changes to take effect
```cli
source ~/.bashrc
```

Usage examples
```cli
$ nodes
192.168.0.101    master
192.168.0.102    worker2
192.168.0.103    worker3
192.168.0.104    worker4
192.168.0.105    worker5

$ workers
worker2
worker3
worker4
worker5
```


## `master-cmd` and `cluster-cmd`

Here we create two command functions:
* `master-cmd` to send a command to be executed by all workers in the cluster
* `cluster-cmd` to send a command to be executed by all nodes in the cluster

The difference between these two is that, sometimes you want workers to do something but not the master, for that case you can use `master-cmd`. And for the case in which you want all nodes in the cluster to do something, you use `cluster-cmd` instead.

Add the function(s) at the bottom of file `~/.bashrc`
```shell
# send a command to be executed by all workers in the cluster
function master-cmd {
  for worker in $(workers)
  do
    ssh $worker "$@"
  done
}

# send a command to be executed by all nodes in the cluster
function cluster-cmd {
  $@
  master-cmd $@
}
```

This will forward all commands passed in the argument (`$@`) of `master-cmd` or `cluster-cmd` to all workers or nodes in the cluster respectively.

Then source the file for changes to take effect
```cli
source ~/.bashrc
```

Usage example
```cli
$ cluster-cmd date
Sat Feb 23 09:42:30 IST 2019
Sat Feb 23 10:38:56 IST 2019
Sat Feb 23 10:42:21 IST 2019
Sat Feb 23 11:21:60 IST 2019
Sat Feb 23 12:53:50 IST 2019
```