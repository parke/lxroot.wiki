### Lxroot tutorials

  * [Tutorial 1 - Install Lxroot](#demo-1)
  * [Tutorial 2 - Use Lxroot to install Alpine Linux in a guest userland](#demo-2)
  * [Tutorial 3 - Build Lxroot inside the guest](#demo-3)
  * [Tutorial 4 - Nest a second guest inside the first guest](#demo-4)

### `vland` tutorials

Note:  The `vland` tutorials may be used independently from the 

  * [Tutorial 5 - Install `vland`](#demo-5)
  * [Tutorial 6 - Use `vland` to install Arch Linux in a guest userland](#demo-6)
  * [Tutorial 7 - Install the Chromium browser inside the guest](#demo-7)
  * [Tutorial 8 - Run Chromium inside the guest](#demo-8)
  * [Tutorial 9 - Build Arch's Lua package inside the guest](#demo-9)
  * [Tutorial 10 - build Arch's Chromium package inside the guest](#demo-9)
  * [Tutorial 11 - build a statically linked Aria2 client](#demo-10)


***


### Tutorial 1 - install Lxroot

**Introduction**
*  Run the following commands in your shell to install Lxroot.
*  Root access is not required.

**Commands**
```
$  wget    -O lxroot.zip  https://github.com/parke/lxroot/archive/refs/heads/master.zip  
$  unzip   lxroot.zip
$  make    -C lxroot-master  test
$  export  PATH="$PATH:$PWD/lxroot-master/bin"
```

**Explanation**
*  Line 1 downloads the Lxroot source code as a zipfile.
*  Line 2 unzips the source code.
*  Line 3 builds and tests the Lxroot source code.
*  Line 4 adds `lxroot` to your `PATH`.


***


###  Tutorial 2 - install Alpine Linux in a guest userland

**Introduction**
*  Tutorial 2 continues from the end of Tutorial 1.
*  Tutorial 2 assumes your machine is `x86_64`.  (If not, adjust accordingly.)

**Commands**
```
$  wget    https://dl-cdn.alpinelinux.org/alpine/v3.15/releases/x86_64/alpine-minirootfs-3.15.0-x86_64.tar.gz
$  tar     xzf  alpine-minirootfs-3.15.0-x86_64.tar.gz
$  mv      TODO  guest
$  lxroot  -n  -r  ./guest/
  #  pwd
  #  id
  #  cat   /etc/issue
  #  apk   update
  #  exit
$  pwd
$  id
$  cat  /etc/issue
```

**Explanation**
*  Line 1 downloads an Alpine minirootfs tarball.
*  Line 2 extracts the tarball.
*  Line 3 renames the extracted directory for convenience.
*  Line 4 `lxroot`s into the extracted directory.
*  On line 4, `-n` grants network access inside the guest.
*  On line 4  `-r` simulates UID = 0 (i.e. root) inside the guest.
*  On line 4, `-n` and `-r` could be combined into `-nr`.
*  Lines 5-9 (the indented lines) are run inside the guest userland.
*  Line 9 exits the guest userland.
*  Lines 10-11 are run on the host.


***


###  Tutorial 3 - build Lxroot inside the guest

**Introduction**
*  Tutorial 3 continues from the end of tutorial 2.

**Commands**
```
$  lxroot   -nr  ./guest/  --  apk  update
$  lxroot   -nr  ./guest/  --  apk  add  build-base
$  lxroot   -n   ./guest/
  $  pwd
  $  id
  $  wget   -O lxroot.zip  https://github.com/parke/lxroot/archive/refs/heads/master.zip  
  $  unzip  lxroot.zip
  $  make   -C lxroot-master  test
  #  exit
```

**Explanation**
*  Line 1 runs `apk update` inside the guest as simulated root.
*  Line 2 runs `apk add build-base` inside the guest as simulated root.
*  Line 3 runs an interactive shell inside the guest.
*  Lines 4-9 are run inside the guest.
   *  Line 4 displays the current working directory.
   *  Line 5 displays the process UID.
   *  Line 6 downloads the Lxroot source code.
   *  Line 7 extracts the Lxroot source code.
   *  Line 8 builds and tests Lxroot.
   *  Line 9 exits the guest.


***


###  Tutorial 4 - nest a second guest inside the first guest

**Introduction**
*  Tutorial 4 continues from the end of tutorial 3.

**Commands**
```
$  id
$  lxroot    -n  ./guest/
  $  export  PATH="$PATH:$PWD/lxroot-master/bin"
  $  wget    https://dl-cdn.alpinelinux.org/alpine/v3.15/releases/x86_64/alpine-minirootfs-3.15.0-x86_64.tar.gz
  $  tar     xzf  alpine-minirootfs-3.15.0-x86_64.tar.gz
  $  mv      TODO  nested_guest
  $  id
  $  lxroot  -nr  ./nested_guest/
    #  id
    #  apk   update
    #  exit
  $  exit
```

**Explanation**
*  Line 1 shows the process uid/gid on the host.
*  Line 2 enters the guest userland.
*  Line 3 adds `lxroot` to your `PATH` inside the guest.
*  Line 4 downloads the Apline `minirootfs` tarball.
*  Line 5 extracts the tarball.
*  Line 6 renames the extracted directory to `nested_guest` for convenience.
*  Line 7 shows the process uid/gid in the guest.
*  Line 8 runs an interactive shell in the nested guest.
*  Line 9 shows the process uid/gid in the nested guest.
*  Line 10 runs `apk update` in the nested guest.
*  Line 11 exits the nested guest.
*  Line 12 exits the guest.


***


###  Tutorial 5 - install vland

Tutorial 5 is independent of tutorial 1-4.

```
$  wget  TODO
$  chmod  +x  ./vland
$  ./vland
```


***


###  Tutorial 6 - install Arch Linux in a guest userland

Tutorial 6 continues from the end of tutorial 5.

```
$  ./vland  --create  arch
$  ./vland  arch  -nr
  #  pwd
  #  id
  #  exit
```


***


###  Tutorial 7 - install the Chromium browser inside the guest

Tutorial 7 continues from the end of tutorial 6.

```
$  ./vland  arch  -nr  --  pacman  -Syu  chromium
```


***


###  Tutorial 8 - run Chromium inside the guest

Tutorial 8 continues from the end of tutorial 7.

```
$  ./vland  arch  -nx  --  chromium
```


***


###  Tutorial 9 - build Arch's Lua package

Tutorial 9 continues from the end of tutorial 7

```
$  
```


***


###  Tutorial 10 - build Arch's Chromium package


***


###  Tutorial 11 - create a static build of `aria2c`

Introduction
*  For certain downloads, `vland` uses the `aria2c` download utility.
*  If `aria2c` is not installed on the host system, `vland` will download a static bulid of `aria2c`.
*  Tutorial 11 shows how I use `vland` to create a static build of `aria2c`.
*  Tutorial 11 is independent of the other tutorials.

```
$  wget     TODO
$  /bin/sh  aria2c-static.sh  --run
$  ls  -lh
```

Explanation:
*  Line 1 downloads my `aria2c-static.sh` script.
*  Line 2 runs my `aria2c-static.sh` script.  This script:
   *  installs vland
   *  installs a Void Linux userland
   *  builds custom versions of key libraries
   *  builds a static build of `aria2c`

***
