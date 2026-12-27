# ports

Portfile collections for me.

# Usage

First time, You need to clone the repository and edit the config file for macports.
After the second time, You only need to sync it.

Clone the repository.

```
$ git clone https://github.com/f110/ports.git
```

Add this repository to /opt/local/macports/sources.conf

```
$ vi /opt/local/etc/macports/sources.conf
file:///path/to/ports
rsync://rsync.macports.org/macports/release/tarballs/ports.tar [default]
```

Some ports is override to default port. Hence, You should add a line above the default.

# Sync to the MacPorts sources directory

Copy the working tree to the directory under `/opt/local/var/macports/sources`.
Dotfiles, `PortIndex` and the `work` symlinks created by `port` are excluded.

```
$ sudo rsync -av --delete --exclude='.*' --exclude='PortIndex*' --exclude='/*/*/work' \
    /path/to/ports/ \
    /opt/local/var/macports/sources/github.com/f110/ports/
```

The trailing slash of the source path is required. Add `-n` to check the changes without copying.
