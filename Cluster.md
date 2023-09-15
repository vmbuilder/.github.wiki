Install software

```shell
apt install -y corosync pacemaker pacemaker-remote pacemaker-resource-agents pcs crm
```

Configure corosync

```
totem {
        version: 2

        # Corosync itself works without a cluster name, but DLM needs one.
        # The cluster name is also written into the VG metadata of newly
        # created shared LVM volume groups, if lvmlockd uses DLM locking.
        cluster_name: debian

        # crypto_cipher and crypto_hash: Used for mutual node authentication.
        # If you choose to enable this, then do remember to create a shared
        # secret with "corosync-keygen".
        # enabling crypto_cipher, requires also enabling of crypto_hash.
        # crypto works only with knet transport
        crypto_cipher: none
        crypto_hash: none
}

logging {
        # Log the source file and line where messages are being
        # generated. When in doubt, leave off. Potentially useful for
        # debugging.
        fileline: off
        # Log to standard error. When in doubt, set to yes. Useful when
        # running in the foreground (when invoking "corosync -f")
        to_stderr: yes
        # Log to a log file. When set to "no", the "logfile" option
        # must not be set.
        to_logfile: yes
        logfile: /var/log/corosync/corosync.log
        # Log to the system log daemon. When in doubt, set to yes.
        to_syslog: yes
        # Log debug messages (very verbose). When in doubt, leave off.
        debug: off
        # Log messages with time stamps. When in doubt, set to hires (or on)
        #timestamp: hires
        logger_subsys {
                subsys: QUORUM
                debug: off
        }
}
quorum {
        # Enable and configure quorum subsystem (default: off)
        # see also corosync.conf.5 and votequorum.5
        provider: corosync_votequorum
}
nodelist {
        # Change/uncomment/add node sections to match cluster configuration
        node {
           ring0_addr: 192.168.1.11
           name: node1
           nodeid: 1
        }
        node {
           ring0_addr: 192.168.1.12
           name: node2
           nodeid: 2
        }
        node {
           ring0_addr: 192.168.1.13
           name: node3
           nodeid: 3
        }
}
```

## Check 

```shell
corosync-quorumtool
```

Result

```
Quorum information
------------------
Date:             Fri Sep 15 05:33:35 2023
Quorum provider:  corosync_votequorum
Nodes:            3
Node ID:          1
Ring ID:          1.12
Quorate:          Yes

Votequorum information
----------------------
Expected votes:   3
Highest expected: 3
Total votes:      3
Quorum:           2  
Flags:            Quorate 

Membership information
----------------------
    Nodeid      Votes Name
         1          1 node1 (local)
         2          1 node2
         3          1 node3
```


# Pacemaker config

Set `hacluster` user password

```
passwd hacluster
New password: PasswdSecr3t
Retype new password: PasswdSecr3t
```

Auth

```
pcs cluster auth
```
