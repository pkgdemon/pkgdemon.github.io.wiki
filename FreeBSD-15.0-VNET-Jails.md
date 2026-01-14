/etc/rc.conf

```
ifconfig_re0="up -tso -vlanhwtso"
cloned_interfaces="bridge0"
create_args_bridge0="inet6 auto_linklocal -ifdisabled addm re0"
ifconfig_bridge0="up SYNCDHCP"
ifconfig_bridge0_ipv6="inet6 accept_rtadv"
jail_enable="YES"
jail_parallel_start="YES"
```

/etc/jail.conf.d/quassel.conf

```
quassel {
    path = "/jails/containers/quassel";
    host.hostname = "quassel";

    # vNET
    vnet;
    vnet.interface = "${epair}b";

    $id = "1";
    $epair = "epair${id}";

    # Create epair and add to existing bridge
    exec.prestart  = "/sbin/ifconfig ${epair} create up";
    exec.prestart += "/sbin/ifconfig bridge0 addm ${epair}a up";
    exec.start     = "/sbin/dhclient ${epair}b";
    exec.start    += "/bin/sh /etc/rc";
    exec.stop      = "/bin/sh /etc/rc.shutdown jail";
    exec.poststop  = "/sbin/ifconfig ${epair}a destroy";

    exec.clean;
    mount.devfs;
    devfs_ruleset = 11;
}
```

/etc/devfs.rules

```
[devfsrules_jail_bpf=11]
add include $devfsrules_jail
add path 'bpf*' unhide
```


HexBSD proof of concept:

<img width="1000" height="600" alt="Screenshot 2026-01-13 at 5 58 11 PM" src="https://github.com/user-attachments/assets/43c653e6-05bb-4b86-8d97-5536bd837670" />

<img width="1000" height="600" alt="Screenshot 2026-01-13 at 6 01 26 PM" src="https://github.com/user-attachments/assets/55c7371f-2af0-4990-934f-8fff612314a9" />


