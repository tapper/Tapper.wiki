# Overview


This is a follow-up to [[HelloWorld]]. Prepare that first and then come back here.

# Install scheduler

```bash
$ cpanm Task::Tapper::Hello::World::Automation
```

# Run Tapper automation

## Start Tapper daemons

You need two automation daemons running, e.g. in several terminals/screen/tmux.

* Automation - Master control program

```bash
  $ tapper-mcp
```

* Automation - event queue

```bash
  $ tapper-mcp-messagereceiver
```

# Create some queues

(There is also always a default 'AdHoc' queue.)

```bash
  $ tapper-testrun newqueue --name x86 --priority=100
  $ tapper-testrun newqueue --name arm --priority=100
```

# Create some hosts

```bash
  $ tapper-testrun newhost --active --queue x86 --name einstein
  $ tapper-testrun newhost --active --queue x86 --name hawking
  $ tapper-testrun newhost --active --queue x86 --name newton

  $ tapper-testrun newhost --active --queue arm --name ali
  $ tapper-testrun newhost --active --queue arm --name hug
  $ tapper-testrun newhost --active --queue arm --name dekkers
```

We should now have a small pool organized in 2 queues:

```bash
  $ tapper-testrun listhost -v
       ID |     Name | Features   |      Active | Testrun ID | Comment | Queues
    ===========================================================================
        4 |      ali |            |      active |       free |         | arm
        6 |  dekkers |            |      active |       free |         | arm
        1 | einstein |            |      active |       free |         | x86
        2 |  hawking |            |      active |       free |         | x86
        5 |      hug |            |      active |       free |         | arm
        3 |   newton |            |      active |       free |         | x86
```

# Create a testplan

Testplans are usually a complex but targeted config.

* View self documentation of a testplan:
```bash
  $ tapper testplan-new tapper testplan-new --file ~/.tapper/testplans/topic/helloworld/example01 -g
```

* Dryrun the testplan to review its details (for experts):
```bash
  $ tapper testplan-new tapper testplan-new --file ~/.tapper/testplans/topic/helloworld/example01 -n
```

* Enqueue the testplan:
```bash
  $ tapper testplan-new tapper testplan-new --file ~/.tapper/testplans/topic/helloworld/example01 --machines=einstein,hawking,newton
```

* Enqueue another testplan
  $ tapper testplan-new tapper testplan-new --file ~/.tapper/testplans/topic/helloworld/example02 --machines=ali,hug,dekkers
```

# View currently scheduled testruns:

```bash
  $ tapper-testrun list --schedule --verbose
```

or at http://localhost:3000/tapper/testruns

# View results

at http://localhost:3000/tapper/reports

# Done.

That was an easy introduction to the automation. Here we started
our testruns locally. 

Tapper can also set up machines from scratch by letting them
boot via NFS and TFTP, let them self-install, reboot and execute its tests.
Tapper provides several approaches: a built-in image-based installer,
autoyast/kickstart/debinstall integration, and via Cobbler.
However, this requires some configuration on your network infrastructure.

To deploy such a full heavy weight automation to run a server pool
for Linux kernel and virtualization, you should discuss your use-case
at IRC irc.freenode.net/#tapper and have a look at [[Deployment|Tapper-Deployment]].
