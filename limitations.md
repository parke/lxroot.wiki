#  Known limitations of `lxroot`

-  [Understanding unprivileged Linux namespaces](#todo)
-  [`suid` and `sgid` bits ignored](#todo)
-  [`chown()` calls will mostly fail](#todo)

***

##  Understanding Unprivileged Linux user namespaces

-  `lxroot` creates virtual software environments via Linux namespaces.
   -  For more info, see [`user_namespaces(7)`](https://man.archlinux.org/man/user_namespaces.7) and [`namespaces(7)`](https://man.archlinux.org/man/namespaces.7.en).
   -  More specifically: `lxroot` uses what I call "unpriveleged" Linux namespaces.
   -  That is, `lxroot` uses only namespace features that are available to non-root users.
   -  Unprivileged Linux namespaces, by their very nature, have limitations.
   -  Lxroot inherits these limitations.
   -  Understanding the limitations of unprivileged namespaces will help you understand (and adapt to) `lxroot`'s own limitations.
   -  There are both advantages and limitations to using unprivileged namespaces.
-  Advantages
   -  `root`-access is not required.
   -  Safety and security:
      -  A process running inside an `lxroot` environment is limited by the Linux kernel itself.
      -  In other words, provided that there are no bugs in the Linux kernel: a process will only be able to perform actions that can be performed by the non-root user who ran `lxroot`.
   -  Performance: namespace functionality is built into the Linux kernel and therefore may be more efficient than alternative virtualization technologies.
-  Limitations
   -  `root`-access is not available to a process running inside the unprivileged namespace.
   -  The `suid` and `guid` bits are ignored.  Consequently: (a) privileged escalation is impossible, and (b) all processes run with the same non-root `uid` and `gid`.
   -  A process inside an unprivileged namespace will be limited to actions that can be performed by the non-root user that ran `lxroot`.

***