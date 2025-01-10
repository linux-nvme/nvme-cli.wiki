# Connect (IPv4)


# Connect (IPv6)
## RDMA (IPv6)
nvme connect arguments that may need IPv6 considerations. A scoped address suffixes the IP address with "%<host-iface>".

```shell
[ --traddr=, -a ] --- transport address. Use scoped address for RDMA over IPv6, e.g. fe80::020c:caff:fe12:2a0c%enp129s0f0np0
[ --host-iface=, -f ] --- host interface (for tcp transport only. Do not use for RDMA over IPv6)
[ --host-traddr=, -w ] --- host traddr (e.g. FC WWN's). Do not use for RDMA over IPv6
```

Example:
```shell
$ nvme-cli-v2.11/.build/nvme connect -t rdma -s 4420 -a fe80::020c:caff:fe12:2a0c%enp129s0f0np0 -i 2 -n nqn.2014-08.com.example:nvme.1
```

## TCP (IPv6)
