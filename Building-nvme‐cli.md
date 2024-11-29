# Minimal build

It's possible to build nvme-cli without using meson (Python based). [muon](https://github.com/muon-build/muon) is an implementation of the meson build system in c99 with minimal dependencies. The [build.sh](https://github.com/linux-nvme/nvme-cli/blob/master/scripts/build.sh) script provides the necessary steps for a minimal build:

 - make
 - gcc
 - git

```shell
$ build.sh -m muon
```

For some older distributions additional packages need to be installed, see sections below

## CentOS 8
```shell 
$ dnf config-manager --set-enabled powertools
$ dnf search glibc
$ dnf provides */libc.a
$ dnf install glibc-static
```

## CentOS 7
```shell
$ yum install glibc-static
```