## Tapper - Test infrastructure

### About

**Tapper** is an infrastructure for all aspects of testing 
inclusive Operating Systems and Virtualization.


It is split into several subprojects - which is good 
for maintenance. To make it easier to find relevant
information we centralize and maintain documentation, 
tutorials, etc. here in the Tapper wiki.

### Overview

#### Tapper is...

* a test *infrastructure*.
* designed to allow an easy start.
* designed to extend to complex test labs
* designed unify lots of different use-cases under a common umbrella
* generic enough to compete with the future
* mature, combining know-how from OSRC with technology from CPAN,
  probably the world's largest test infrastructure

#### Tapper originated...

at AMD's [Operating System Research Center](http://amd64.org) where it
serves as umbrella for all QA. It integrates 10+ years of QA know-how
and Linux testing expertise since 2008. It is now also the
infrastructure behind the Perl benchmarking infrastructure
[Perl::Formance](http://perlformance.net).

#### Tapper provides...

* extreme continuous integration though setting up complete machines
  from scratch
* test facilities for the Linux kernel, virtualization based on Xen
  and KVM, and running in simulators (like simnow)
* benchmark tracking facilities
* support lots of other scenarios, like suspend/resume or distributed
  network tests
* powerful, advanced query language for test result evaluation and
  forensics
* a powerful scheduler to maximize utilization of a machine pool with
  different use-cases organized in queues with bandwidths/priorities

#### Tapper APIs...

* do not require dependencies to talk to them
* allow integration of your existing infrastructure with nothing more
  like shell scripts using "echo" and "netcat"

#### Tapper encourages...

the use of language diversity for writing tests by building upon TAP,
the mature "Test Anything Protocol", supported in about 20 programming
languages.

#### Tapper co-operates...

with

* autotest
* Codespeed
* TaskJuggler

#### Related material

* [Overview](http://www.amd64.org/fileadmin/user_upload/pub/linuxcon_eu_2011_linux_and_virtualization_testing_with_tapper.pdf)
  presentation at Linuxcon Europe 2011
* [TAP Juggling](http://amd64.org/fileadmin/user_upload/pub/yapc_eu_2011_tapjuggling.pdf)
  at YAPC::EU 2011
* [Query API](http://www.amd64.org/fileadmin/user_upload/pub/yapc_eu_2009_cinderella_tap.pdf)
  at YAPC::EU 2009
