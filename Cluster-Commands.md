<img src="https://image.flaticon.com/icons/svg/2535/2535492.svg" width="100px" height="100px"/>


# Cluster Commands

The following are user-defined cluster command functions that will also facilitate communication across the cluster network. Many thanks to [Andrew and his guide](https://dev.to/awwsmm/building-a-raspberry-pi-hadoop-spark-cluster-8b2) for coming up with this idea.

All of these `functions` are to be defined in each Pi's `~/.bashrc` file and note that some of these depend on having the IP addresses mapped to each hostname in the `/etc/hosts` file.

* [Back-up file `~/.bashrc`](#back-up-file-bashrc)
* [`nodes` command ](#nodes-command)
* [`workers` command](#workers-command)
* [`master-cmd` command](#master-cmd-command)
* [`cluster-cmd` command](#cluster-cmd-command)
    * [`date` sync](#date-sync)
* [`cluster-reboot` command](#cluster-reboot-command)
* [`cluster-shutdown` command](#cluster-shutdown-command)
* [`node-scp` command](#node-scp-command)
* [`cluster-scp` command](#cluster-scp-command)
* [All commands](#all-commands)


# Back-up file `~/.bashrc`

Before we proceed, let's back up current `~/.bashrc` file in every Pi just in case
```cli
cp ~/.bashrc ~/.bashrc.bak
```

If you mess up the file, you can always revert back your changes using
```cli
cp ~/.bashrc.bak ~/.bashrc
source ~/.bashrc
```


# `nodes` command

Return the IP address and mapped hostname of each node in the cluster.

Edit `~/.bashrc`
```cli
nano ~/.bashrc
```

Add at the bottom of the file
```shell
# return the IP address and mapped hostname of each node in the cluster
function nodes {
  grep "master" /etc/hosts | awk '{print $0}' && \
  grep "worker" /etc/hosts | awk '{print $0}'
}
```

Source for changes to take effect
```cli
source ~/.bashrc
```

Usage example
```cli
$ nodes
192.168.0.101    master
192.168.0.102    worker2
192.168.0.103    worker3
192.168.0.104    worker4
192.168.0.105    worker5
```


# `workers` command

Return only the hostname of each worker in the cluster.

Edit `~/.bashrc`
```cli
nano ~/.bashrc
```

Add at the bottom of the file
```shell
# return only the hostname of each worker in the cluster
function workers {
  grep "worker" /etc/hosts | awk '{print $2}'
}
```

Source for changes to take effect
```cli
source ~/.bashrc
```

Usage example
```cli
$ workers
worker2
worker3
worker4
worker5
```


# `master-cmd` command

Send a command to be executed by all workers in the cluster.

Edit `~/.bashrc`
```cli
nano ~/.bashrc
```

Add at the bottom of the file
```shell
# send a command to be executed by all workers in the cluster
function master-cmd {
  for worker in $(workers)
  do
    ssh $worker "$@"
  done
}
```

Source for changes to take effect
```cli
source ~/.bashrc
```

Usage example
```cli
$ master-cmd date
Sat Feb 23 10:38:56 IST 2019
Sat Feb 23 10:42:21 IST 2019
Sat Feb 23 11:21:60 IST 2019
Sat Feb 23 12:53:50 IST 2019
```


# `cluster-cmd` command

Send a command to be executed by all nodes in the cluster.

The difference between these `master-cmd` and `cluster-cmd` is that sometimes you want workers to do something but not the master, for that case you can use `master-cmd`. And for the case in which you want all nodes in the cluster to do something, you use `cluster-cmd` instead.

Edit `~/.bashrc`
```cli
nano ~/.bashrc
```

Add at the bottom of the file
```shell
# send a command to be executed by all nodes in the cluster
function cluster-cmd {
  master-cmd $@
  $@
}
```

Source for changes to take effect
```cli
source ~/.bashrc
```

Usage example
```cli
$ cluster-cmd date
Sat Feb 23 10:38:56 IST 2019
Sat Feb 23 10:42:21 IST 2019
Sat Feb 23 11:21:60 IST 2019
Sat Feb 23 12:53:50 IST 2019
Sat Feb 23 09:42:30 IST 2019
```

**Note**: The reason for `$@` being after `master-cmd $@` is so that the command is executed in the workers first and then in the master node. If a command was to be executed in the master node first and a `reboot` or `shutdown` command is passed then the master would be halted before it can tell the workers what they were supposed to do, thus rebooting/shutting down the master but not the rest of the nodes.


## `date` sync

As you may have seen, each Pi's date and time may not be synchronized. It may not be a problem now, but for those people who intend on creating "crontab" jobs, which are nothing more but scheduled job or tasks, it could be a critical issue.

First, we need to make sure `htpdate` is installed on all of our Pi boards
```cli
cluster-cmd "sudo apt install htpdate -y > /dev/null 2&1"
```

That will align the nodes within +/- 10 seconds.

A more reliable and robust way is to have them synchronized using a remote server such as `time.nist.gov`
```cli
cluster-cmd sudo htpdate -a -l time.nist.gov
```

This may take a few minutes before it finished yet it will sync all clocks. Being off by less than 5 seconds is good enough.


# `cluster-reboot` command

Reboot all nodes in the cluster at the same time.

Edit `~/.bashrc`
```cli
nano ~/.bashrc
```

Add at the bottom of the file
```shell
# reboot all nodes in the cluster at the same time
function cluster-reboot {
  cluster-cmd sudo shutdown -r now
}
```

Source for changes to take effect
```cli
source ~/.bashrc
```

Usage example
```cli
cluster-reboot
```


# `cluster-shutdown` command

Shutdown all nodes in the cluster at the same time.

Edit `~/.bashrc`
```cli
nano ~/.bashrc
```

Add at the bottom of the file
```shell
# shutdown all nodes in the cluster at the same time
function cluster-shutdown {
  cluster-cmd sudo shutdown now
}
```

Source for changes to take effect
```cli
source ~/.bashrc
```

Usage example
```cli
cluster-shutdown
```


# `node-scp` command

Transfer files between two nodes.

_Section under construction!_


# `cluster-scp` command

Transfer (secure copy) files from one node to all other nodes.

Edit `~/.bashrc`
```cli
nano ~/.bashrc
```

Add at the bottom of the file
```shell
# transfer files from one node to all other nodes
function cluster-scp {
  for worker in $(workers)
  do
    cat $1 | ssh $worker "sudo tee $1" > /dev/null 2>&1
  done
}
```

Source for changes to take effect
```cli
source ~/.bashrc
```

Usage example
```cli
cluster-scp ~/.bashrc
```

This copies over (overwrite) the `.bashrc` file to all workers.


# All commands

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

# send a command to be executed by all workers in the cluster
function master-cmd {
  for worker in $(workers)
  do
    ssh $worker "$@"
  done
}

# send a command to be executed by all nodes in the cluster
function cluster-cmd {
  master-cmd $@
  $@
}

# reboot all nodes in the cluster at the same time
function cluster-reboot {
  cluster-cmd sudo shutdown -r now
}

# shutdown all nodes in the cluster at the same time
function cluster-shutdown {
  cluster-cmd sudo shutdown now
}

# transfer files from one node to all other nodes
function cluster-scp {
  for worker in $(workers)
  do
    cat $1 | ssh $worker "sudo tee $1" > /dev/null 2>&1
  done
}

```