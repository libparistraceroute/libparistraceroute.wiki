# Tests
## Test your installation

You can now compile several tools using libparistraceroute (`traceroute`, `paris-traceroute`, `paris-ping`). You may for instance compile the paris-traceroute command-line tool:

```shell
cd paris-traceroute
make all install
```

Note that `paris-traceroute` program needs to create raw socket and thus requires to be run as root:

```shell
paris-traceroute 8.8.8.8
```

## Running `paris-traceroute` as a normal user (TO FIX)

Alternatively you can use `setpcap` as root to allow a normal user to run this program.
  * Debian:

```shell
apt install libcap2-bin
```

Run this command as root :

```shell
setcap cap_net_raw+ep /usr/local/bin/paris-traceroute
LD_LIBRARY_PATH="/usr/local/lib" paris-traceroute -n 1.1.1.2
```
## Testing custom network topologies with `fakeroute`

`fakeroute` is a script used to debug `traceroute`-like tool. For further details, please visit the [dedicated repository](https://github.com/libparistraceroute/fakeroute). 

# Troubleshooting
## `libparistraceroute.so` not found

*Symptoms:*

libparistraceroute is not found, but is properly installed in /usr/local/lib:

```shell
# paris-traceroute -n 8.8.8.8
paris-traceroute: error while loading shared libraries: libparistraceroute-1.0.so.1: cannot open shared object file: No such file or directory
```

```shell
# ldd $(which paris-traceroute)
        linux-vdso.so.1 (0x00007fffbb997000)
        libparistraceroute-1.0.so.1 => not found
        libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007f42075c4000)
        /lib64/ld-linux-x86-64.so.2 (0x00007f420798a000)
```

*Solution 1 (recommanded):*

1) Verify whether `/usr/local/lib` is present in the `ld.so.conf` configuration. If `ld.so.conf` is properly configured, you should have a similar result (if not, fix your `ld.so.conf` configuration):

```shell
# grep -nr "/usr/local/lib" /etc/ld.so.conf*
/etc/ld.so.conf.d/libc.conf:2:/usr/local/lib
```

2) Run:

```shell
ldconfig
```

3) Recompile `libparistraceroute` and `paris-traceroute`:

```shell
cd ~/git/paris-traceroute.libparistraceroute/libparistraceroute
make all install
```

4) `paris-traceroute` should be now properly linked:

```shell
# ldd $(which paris-traceroute)
        linux-vdso.so.1 (0x00007fff822f4000)
        libparistraceroute-1.0.so.1 => /usr/local/lib/libparistraceroute-1.0.so.1 (0x00007f1870e8b000)
        libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007f1870ae2000)
        /lib64/ld-linux-x86-64.so.2 (0x00007f18710ce000)
```

*Solution 2:*

Indicate the folder containing libparistraceroute*.so*:
```
LD_LIBRARY_PATH="/usr/local/lib" paris-traceroute -n 1.1.1.2
```