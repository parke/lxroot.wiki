#  Other software virtualization tools

For reference, here is a partial list of some other software virtualization tools, in approximate(?) order from lightest to heaviest:

|  Virtualization tool   |  Language  |  Approximate SLOC             |  Dependencies                      | Static binary |
|  ---                   |  :-:       |  ---                          |  ---                               | :-:           |
|  `chroot`              |  C         |  370 (plus various includes)  |  gnulib, other parts of coreutils  |               |
|  `unshare`             |  C         |  620 (plus various includes)  |  other parts of util-linux?        |               |
|  **Lxroot**            |  **C++**   |  **1,400**                    |  **standard libraries only**       |  **169 kB**   |
|  **vland**             |  **Shell** |  **1,200 + Lxroot**           |  **Dash (or Busybox) + Lxroot**    |               |
|  bubblewrap (Flatpak)  |  C         |  4,200                        |  standard libraries only?          |               |
|  Bubblejail            |  Python    |  2,700 + bubblewrap           |  Python + bubblewrap (and more?)   |               |
|  PRoot                 |  C         |  21,000                       |  libarchive, libtalloc, uthash(?)  |  1,046 kB     |
|  udocker               |  Python    |  21,000                       |  Python + more                     |               |
|  Firejail              |  C         |  43,000                       |  (possibly none?)                  |               |
|  Singularity           |  Go        |  72,000                       |  (not yet researched)              |               |
|  LXC                   |  C         |  77,000                       |  (not yet researched)              |               |
|  LXD                   |  Go        |  190,000                      |  (not yet researched)              |               |
|  podman.io             |  Go        |  1,100,000                    |  (not yet researched)              |               |
|  Docker                |  Go        |  10,000,000                   |  (not yet researched)              |               |
|  OpenVZ                |  C         |  custom Linux kernel          |  requires a custom Linux kernel    |               |

Sources:  
*  **[chroot](https://www.gnu.org/software/coreutils/coreutils.html)**
[sloc](https://github.com/coreutils/coreutils/blob/master/src/chroot.c)
[deps](https://www.gnu.org/software/gnulib/)
*  **[unshare](https://git.kernel.org/pub/scm/utils/util-linux/util-linux.git)**
[sloc](https://github.com/karelzak/util-linux/blob/master/sys-utils/unshare.c)
*  **[Lxroot](https://github.com/parke/lxroot)**
static
*  **[bubblewrap](https://github.com/containers/bubblewrap)**
[sloc](https://github.com/containers/bubblewrap)
[openhub](https://www.openhub.net/p/bwrap)
*  **[Bubblejail](https://github.com/igo95862/bubblejail)**
[sloc](https://github.com/igo95862/bubblejail/tree/master/bubblejail)
*  **[PRoot](https://proot-me.github.io/)**
[sloc](https://www.openhub.net/p/proot)
[deps](https://github.com/proot-me/proot#dependencies)
[static](https://github.com/proot-me/proot/releases)
*  **[udocker](https://github.com/indigo-dc/udocker)**
[sloc](https://www.openhub.net/p/udocker)
[deps](https://indigo-dc.github.io/udocker/installation_manual.html#1-dependencies)
[more deps](https://indigo-dc.github.io/udocker/installation_manual.html#6-external-tools-and-libraries)
*  **[Firejail](https://firejail.wordpress.com/)**
[sloc](https://www.openhub.net/p/firejail)
*  **[LXC](https://linuxcontainers.org/)**
[sloc](https://www.openhub.net/p/lxc)
*  **[LXD](https://linuxcontainers.org/)**
[sloc](https://www.openhub.net/p/lxd)
*  **[Podman](https://podman.io/)**
[sloc](https://www.openhub.net/p/podman)
*  **[Docker](https://www.docker.com/)**
[sloc](https://www.openhub.net/p/docker)
*  **[OpenVZ](https://openvz.org/)**

## Possibly also of interest

*  **[binctr](https://github.com/genuinetools/binctr)** as [mentioned by bubblewrap](https://github.com/containers/bubblewrap#related-project-comparison-runcbinctr)
*  **[fakeroot-ng](https://fakeroot-ng.lingnu.com/)**
*  **[runc](https://github.com/opencontainers/runc)** as [mentioned by bubblewrap](https://github.com/containers/bubblewrap#related-project-comparison-runcbinctr)
*  **[Sandstorm](https://sandstorm.io/)** as [mentioned by bubblewrap](https://github.com/containers/bubblewrap#related-project-comparison-sandstormio)
*  **[sydbox](https://pink.exherbo.org/)** at [sr.ht](https://sr.ht/~alip/sydbox/), [github mirror](), [legacy homepage?](https://sydbox.exherbo.org/)
