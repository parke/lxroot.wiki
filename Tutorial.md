### Lxroot tutorials

  * [Tutorial 1 - install Lxroot](#demo-1)
  * [Tutorial 2 - install Alpine Linux in a guest userland](#demo-2)
  * [Tutorial 3 - build Lxroot inside the guest](#demo-3)
  * [Tutorial 4 - nest a second guest inside the first guest](#demo-4)

### `vland` tutorials

  * [Tutorial 5 - install vland](#demo-5)
  * [Tutorial 6 - install Arch Linux in a guest userland](#demo-6)
  * [Tutorial 7 - install the Chromium browser inside the guest](#demo-7)
  * [Tutorial 8 - run Chromium inside the guest](#demo-8)
  * [Tutorial 9 - build Chromium inside the guest](#demo-9)
  * [Tutorial 10 - build a statically linked Aria2 client](#demo-10)

***

### Tutorial 1 - install Lxroot

Run the following commands in your shell to install Lxroot.  Root access is not required.

```
$  wget    -O lxroot.zip  https://github.com/parke/lxroot/archive/refs/heads/master.zip  
$  unzip   lxroot.zip
$  make    -C lxroot-master  test
$  export  PATH="$PATH:$PWD/lxroot-master/bin"
```

***

###  Tutorial 2 - install Alpine Linux in a guest userland

Tutorial 2:
*  continues from the end of Tutorial 1.
*  assumes your machine is `x86_64`.  (If not, adjust accordingly.)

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

Explanation:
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

Tutorial 3 continues from the end of tutorial 2.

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

Explanation:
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

Tutorial 4 continues from the end of tutorial 3.

```
$  lxroot  -n  ./guest/
  $  pwd  #  display the current working directory
  $  id    #  display the current UID
  $  cat  /etc/issue
  


  $  pwd
  $  id
  



***

###  Tutorial 5 - install vland

***

###  Tutorial 6 - install Arch Linux in a guest userland

***

###  Tutorial 7 - install the Chromium browser inside the guest

***

###  Tutorial 8 - run Chromium inside the guest

***

###  Tutorial 9 - build Chromium inside the guest

***

###  Tutorial 10 - build a statically linked Aria2 client
