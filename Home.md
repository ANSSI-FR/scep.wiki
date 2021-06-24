# Welcome to SCEP

The goal of **SCEP** is to introduce **restrictions** on **interactions** between **implicit domains**.

It came from the observation that on a modern Linux install, the userspace already defines some **implicit domains** through different means:

  * _systemd_ generates a whole cgroup hierarchy divided between system and user "slices" and then further divided into individual services.
  * container management systems like _docker_, _lxc_ or _podman_ also usually use cgroups and/or a combination of namespaces to enforce separation between containers.
  * _web browsers_ and security-minded applications are already isolating specific processes into individual namespaces (_firefox_ nowadays typically creates one user namespace per tab).

These **userspace defined domains** are now widespread and it is an opportunity considering that defining proper **domains** was a major problem in previous security mechanisms (_SELinux_ or _AppArmor_ for example).

The idea behind **SCEP** is to therefore take advantage of the information we have (cgroup and namespace memberships mainly) in order to enforce additional **restrictions**.