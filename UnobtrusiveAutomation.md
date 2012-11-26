# Overview


This is a follow-up to [[HelloWorld]]. Get this first and then come back here.

# Install scheduler

A workaround first:

```bash
$ cpanm SCHWIGON/Net-SSH-Perl-1.34.1.tar.gz
```

Continue the normal way:

```bash
$ cpanm Tapper::MCP
$ cpanm Tapper::MCP::MessageReceiver
```

# Reconfigure Tapper

**That's just for early adopters, adapt to latest changes:**

```bash
$ cpanm TAPPER/Tapper-MCP-MessageReceiver-4.1.3.tar.gz
$ cpanm TAPPER/Tapper-Cmd-4.1.2.tar.gz
$ cpanm TAPPER/Tapper-Config-4.1.2.tar.gz
$ cpanm TAPPER/Tapper-CLI-4.1.2.tar.gz
$ rm -f ~/.tapper/tapper.cfg     # to regenerate it
$ tapper init --default          # does not overwrite existing files
```

# Run Tapper automation

## Start Tapper daemons

You need two automation daemons running, e.g. in several terminals.

* Automation - Master control program

```bash
  $ tapper-mcp
```

* Automation - event queue

```bash
  $ tapper-mcp-messagereceiver
```

# Create hosts

```bash
  $ tapper-testrun newhost --name einstein
  $ tapper-testrun newhost --name hawking
  $ tapper-testrun newhost --name turing
  $ tapper-testrun newhost --name ali
```

# Create a testplan

* View self documentation of a testplan:
```bash
  $ tapper testplan-new tapper testplan-new --file ~/.tapper/testplans/topic/helloworld/example01 -g
```

* Dryrun the testplan to review its details (for experts): 
```bash
  $ tapper testplan-new tapper testplan-new --file ~/.tapper/testplans/topic/helloworld/example01 -n
```

* Enqueue the testplan (respectively its resulting testruns, which can be many):
```bash
  $ tapper testplan-new tapper testplan-new --file ~/.tapper/testplans/topic/helloworld/example01
```

# View currently scheduled testruns:

```bash
  $ tapper-testrun list --schedule --verbose
```



# Done.

To deploy a full heavy weight automation to run a server pool
for Linux kernel and virtualization, you should discuss your use-case
at IRC irc.freenode.net/#tapper or try [[Deployment|Tapper-Deployment]].
