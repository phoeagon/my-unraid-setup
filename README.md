My Unraid Setup
======================

I use `git` to track my `/boot/` in unraid.

This helps me back up changes, rollback if necessary, and learn
how Unraid works.

Since unraid uses FAT file systems, it's not a good idea to
to store `.git` on it.

```
mkdir -p /mnt/disk1/.boot.git

cd /boot/
git init --separate-git-dir=/mnt/disk1/.boot.git
git add boot/*
git commit -am "initial commit on unraid setup"

git config core.filemode false
git config gc.auto 1
git config gc.autoPackLimit 1
```

with a .gitignore file like this:

```
EFI/
System Volume Information/
bzfirmware
bzfirmware.sha256
bzimage
bzimage.sha256
bzmodules
bzmodules.sha256
bzroot
bzroot-gui
bzroot-gui.sha256
bzroot.sha256
changes.txt
ldlinux.c32
ldlinux.sys
license.txt
logs/
make_bootable.bat
make_bootable_linux
make_bootable_mac
memtest
memtest.sha256
syslinux/
```

I'm not storing the files to any external servers.

If you want to avoid storing secrets, also do:

```
# in .gitignore
*.key
*.pem
*.crt
shadow
secrets/
wireguard/
```