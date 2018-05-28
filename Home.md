This wiki aims at gathering some useful resources for installing, using and contributing to libparistraceroute.
You can get started using the sidebar on the left side.

## About Paris Traceroute

Paris Traceroute is a fundamental upgrade to the standard Traceroute tool that exists on all of the major operating systems. Standard Traceroute was not designed to take into account the presence of load balancing routers, which are widely deployed in today’s Internet, both at the core and at its edges. As a result, standard Traceroute is not aware that there are often multiple paths between a source and a destination in the Internet: the paths will split at a load balancing router at one point along the route and then reconverge some hops later. Standard traceroute is incapable of furnishing this information to its users and instead reports what it states to be a single path but is instead a confusing mixture of pieces of multiple paths. Paris Traceroute is aware of the multiple paths and can report on any single one of them accurately, as well as on all of them.

## Versions of Paris Traceroute

There is two existing implementation of Paris Traceroute:
  * the new implementation written in C and based on libparistraceroute (for further details, see its [ParisTracerouteMdaFutureFeatures current status] and the [Installation](Installation),
  * the old implementation written in C++ available here: [bin](http://paris-traceroute.net/)  [src](https://code.google.com/p/paris-traceroute/source/checkout?repo=paris-traceroute-old).

You are *strongly* encouraged to use the C implementation if its status fits your needs since the C++ one is *not* supported anymore.

## Tools

This repository provides the implementation, built on top of `libparistraceroute`:
* The new version of Paris-traceroute (`paris-traceroute ...` )
* The new version of MDA (`paris-traceroute -a mda ...`)
* An implementation of Tokyo ping (`paris-ping ...`)

## References

For further details about the tools provided by this repository, you could read the following articles.

Paris-traceroute:
* [Avoiding traceroute anomalies with Paris traceroute](http://ieeexplore.ieee.org/abstract/document/4261334/)

MDA:
* [Multipath tracing with Paris traceroute](http://ieeexplore.ieee.org/abstract/document/4261334/)
* [Collecter un nombre inconnu de coupons (in french)](https://hal.archives-ouvertes.fr/hal-01787252)

Tokyo-ping:
* [From paris to tokyo: On the suitability of ping to measure latency](https://dl.acm.org/citation.cfm?id=2504765)

## Join the Paris Traceroute development team

Many network measurement projects are interested in integrating Paris Traceroute's capabilities into their tools. To make this possible, we have taken the monolithic command-line version of Paris Traceroute, written in C++, and refactored it into a highly modular library, libparistraceroute, written in C. At the time, the library is functional but many features remain to be added.

We welcome people who are enthusiastic about free, open source code development in general and network measurements in particular.

*For more information, and to join us*:
  * Read our [overview of libparistraceroute](Overview)
  * Visit our [ideas page](Ideas)
  * Write to us through the [Paris Traceroute Google Group](mailto:paris-traceroute@googlegroups.com)
  * Chat with us on the #paris-traceroute IRC channel (irc.freenode.org)