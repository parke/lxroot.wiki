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
$  lxroot  -n  -r  TODO
  #  pwd
  #  id
  #  cat   /etc/issue
  #  apk   update
  #  exit
$  pwd
$  id
```

Explanation:
*  `lxroot -n` grants network access
*  `lxroot -r` simulates UID = 0 (i.e. root)
*  `-n` and `-r` can be combined into `-nr`
*  The indented commands are run inside the guest userland.

***

###  Tutorial 3 - build Lxroot inside the guest

***

###  Tutorial 4 - nest a second guest inside the first guest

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
