# Lxroot - a software virtualization tool


### About Lxroot

`lxroot` is a lightweight alternative to `chroot`, Docker, and other software virtualization tools.

`lxroot` allows a non-root user to easily and safely create a "chroot-style" virtual software environment (via Linux namespaces), and then run one or more programs (a "guest userland") inside that environment.

###  Quickstart tutorial

**Introduction**

If you are running Linux on x86_64, then the quickest way to start using `lxroot` is to use [**`vland`**](https://github.com/parke/vland).  `vland` is a convenience wrapper that automates many of the steps involved in using `lxroot`.

The below tutorial: installs Arch Linux on a guest named `arch-guest`; installs the `chromium` package on the guest; and finally, runs `chromium` web browser on the guest.

**Commands**

```
$  wget  https://github.com/parke/vland/raw/main/vland
$  /bin/sh  vland  --create  arch  arch-guest
$  /bin/sh  vland  --pkg  arch-guest  install  chromium
$  /bin/sh  vland  arch-guest  -nx  --  chromium
```

`vland` can also build, install, and run packages inside the guest:

```
$  /bin/sh  vland  --pkg  arch-guest  build-install  lua
$  /bin/sh  vland  arch-guest  --  lua  -v
```

These are just a few of `lxroot`'s [many use cases](https://github.com/parke/lxroot/wiki/use_cases).


### Videos

-  Lxroot presentation at PackagingCon 2021:  [**abstract**](https://pretalx.com/packagingcon-2021/talk/PMPUSW/)  |  [**slides**](https://pretalx.com/media/packagingcon-2021/submissions/PMPUSW/resources/20211110_Lxroot_7ILURuB.pdf)  |  [**video**](https://www.youtube.com/watch?v=1rw7ww0k_mk)


### Lxroot and `vland`

While you can run `lxroot` directly, I recommend learning `vland` first.

[**`vland`**](https://github.com/parke/vland) is a virtual userland manager.  `vland` is implemented as a convenience wrapper around `lxroot`.  `vland` can automatically download, install, and configure a guest userland for use with `lxroot`.  Both `vland` and `lxroot` operate without root access.


###  Supported guest Linux distributions

The below table summarizes the Linux distributions that I have used as guests with `vland` and `lxroot`.  

|  Guest distro  |  Can install as guest?  |  Can install packages?  |  Can build packages?  |
|  :--           |  :-:                    |  :-:                    |  :-:                  |
|  Alpine        |  yes                    |  yes                    |  yes                  |
|  Arch          |  yes                    |  yes                    |  yes                  |
|  Ubuntu        |  work in progress       |  work in progress       |  probably             |
|  Void          |  yes                    |  yes                    |  probably             |

Other Linux distributions may also work inside `lxroot`.  (Some level of custom shimming may be required.)

Due to `lxroot`'s safety, simplicity, efficiency, and ability to run without root access, `lxroot` has a few [limitations](https://github.com/parke/lxroot/wiki/limitations).  These limitations may or may not affect your particular use case.


### Learn more

*  `vland`
   *  [use cases](https://github.com/parke/lxroot/wiki/use_cases)
   *  [tutorial](https://github.com/parke/vland/wiki/tutorial) - installation and usage
   *  [man page](https://github.com/parke/vland/wiki/man_page)
   *  [wiki](https://github.com/parke/lxroot/wiki)
* `lxroot`
   *  [tutorial](https://github.com/parke/lxroot/wiki/tutorial) - installation and usage
   *  [man page](https://github.com/parke/lxroot/wiki/man_page)
   *  [limitations](https://github.com/parke/lxroot/wiki/limitations)