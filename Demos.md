### Lxroot

  * [Tutorial 1 - install Lxroot](#demo-1)
  * [Tutorial 2 - install Alpine Linux in a guest userland](#demo-2)
  * [Tutorial 3 - build Lxroot inside the guest](#demo-3)
  * [Tutorial 4 - nest a second guest inside the first guest](#demo-4)

### `vland`

  * [Tutorial 5 - install vland](#demo-5)
  * [Tutorial 6 - install Arch Linux in a guest userland](#demo-6)
  * [Tutorial 7 - install the Chromium browser inside the guest](#demo-7)
  * [Tutorial 8 - run Chromium inside the guest](#demo-8)
  * [Tutorial 9 - build Chromium inside the guest](#demo-9)
  * [Tutorial 10 - build a statically linked Aria2 client](#demo-10)

### Tutorial 1 - install Lxroot

```
$  wget    -O lxroot.zip  https://github.com/parke/lxroot/archive/refs/heads/master.zip  
$  unzip   lxroot.zip
$  make    -C lxroot-master  test
$  export  PATH="$PATH:$PWD/lxroot-master/bin"
```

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





  * [Demo 3 - build Lxroot inside the guest](#demo-3)






Demo #1 will create an Alpine Linux guest userland, and then run an interactive shell inside the guest userland.  Demo #1 consumes approximately 9MB of disk space in `/tmp/lxroot-demo`.  Creating the Alpine Linux userland is very simple.  All Demo #1 needs to do is download and untar an official Alpine Linux `minirootfs` tarball, and then copy in an appropriate `/etc/resolv.conf` file.

Run Demo #1 as follows:

    $  make  demo
    
When you run the demo, you should see something like this:

    mkdir  -p  /tmp/lxroot-demo/bin
    g++  -g   -fmax-errors=2  -Wall  -Werror  -Wextra  -Wno-unused-parameter  lxroot.cpp  -o /tmp/lxroot-demo/bin/lxroot
    cp  bin/lxroot  /tmp/lxroot-demo/lxroot
    bash  demo.sh  demo1  /tmp/lxroot-demo

    #  ( Welcome to the demo of lxroot!                       )
    #  ( This demo creates an Alpine Linux guest userland and )
    #  ( then runs an interactive shell inside it.            )

    +  cd /tmp/lxroot-demo

    #  ( Alpine Linux minirootfs - file found             )
    #  ( Alpine Linux minirootfs - file checksum is valid )

    +  mkdir demo1
    +  tar xzf dist/alpine-minirootfs-3.13.5-x86_64.tar.gz -C demo1
    +  cp /etc/resolv.conf demo1/etc/

    #  ( We will now run the following command to start an interactive  )
    #  ( shell inside the Alpine Linux guest userland:                  )
    #  (                                                                )
    #  (   ./lxroot  -nr  demo1                                         )
    #  (                                                                )
    #  ( The '-n' option allows network access.                         )
    #  ( The '-r' option maps the uid and gid to zero.  In other words, )
    #  (   '-r' simulates being the root user.                          )
    #  ( 'demo1' is the name of the directory that contains the         )
    #  (   Alpine Linux guest userland.                                 )
    #  (                                                                )
    #  ( The prompt inside the demo should be something like:           )
    #  (                                                                )
    #  (   root  -nr  ./demo1  ~                                        )
    #  (                                                                )
    #  ( 'root'    is the name of the (possibly simulated) user         )
    #  ( '-nr'     is a summary of some of the command line options     )
    #  ( './demo1' is the name of the newroot directory                 )
    #  ( '~'       is the name of the current working directory         )

    +  exec ./lxroot -nr demo1

    root  -nr  ./demo1  ~  

### Demo 2

Lxroot makes it easy to create a child Lxroot nested inside a parent Lxroot.

The below commands will:

- enter the guest userland created by Demo #1
- install the GCC compiler inside the Demo #1 userland
- use GCC to compile Lxroot inside the Demo #1 userland
- create a nested child Alpine userland inside the Demo #1 userland
- lxroot into the nested child Alpine userland.

These commands will use approximately 221MB of disk space in `/tmp/lxroot-demo`.

To run Demo #2, please run the following commands:

    ####  To enter the demo #1 userland, run:
    $  make  demo
    ####  Then, inside the demo #1 userland, run:
    $  apk  update
    $  apk  add  build-base  git
    $  git  clone  https://github.com/parke/lxroot.git
    $  cd  lxroot
    $  make  build
    ####  Then, to run the unit tests inside the demo #1 userland, run:
    $  apk  add  bash  coreutils
    $  make  unit
    ####  Then, to nest a second userland inside of the demo #1 userland, run:
    $  make  demo


### Demo 3

(Todo.)

### Demo 4

As an example, let's try to do the following:

1.  install `vland`
2.  use `vland` to install an Arch Linux userland named `arch`
3.  install the Chromium web browser inside the `arch` userland
4.  run the Chromium web browser inside the `arch` userland

Here's how to do that:

```
$  wget  https://github.com/parke/vland/raw/main/vland
$  chmod  +x  vland
$  ./vland  --create  arch
$  ./vland  arch  -nr  --  pacman  -Syu  chromium
$  ./vland  arch  -nx  --  chromium
```

**Some comments**

*  By default, userlands are installed in `$HOME/vland`.
*  `vland` uses `lxroot`. `vland` may also use the [`aria2c`](https://github.com/aria2/aria2) download utility.  If either or both are absent, `vland` will download and use statically compiled versions as needed.
*  In the command `./vland  arch  -nr`, the `-nr` option grants network access and simulates a UID of zero (i.e. `root`).
*  In the command `./vland  arch  -nx`, the `-nx` option grants network access and shares the host's Xorg server.
*  All of the options after `./vland arch` are simply passed through to `lxroot`.
*  At present `vland` can create `alpine`, `arch`, `void` and `void-musl` userlands.
*  It should be fairly straightforward to extend `vland` to support architecures beyond `x86_64`.

The full syntax of the two `./vland` commands in the above example is:

```
vland  --create  distro  [userland]  [overlay]
vland  overlay  [userland]  [option ...]  [-- command [arg ...]]
```

By default, `vland` always uses both a "userland" and an "overlay".  (I will explain the difference later.)  If only one is specified, then both the userland and overlay will have the same name.

As I said previously, any `option(s)` and `command` are simply passed through to `lxroot`.  Please refer to the Lxroot documentation for further details.

### Demo 5

### Demo 6

### Demo 7
