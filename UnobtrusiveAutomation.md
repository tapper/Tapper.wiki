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
$ rm -f ~/.tapper/tapper.cfg
$ tapper init --default
```

# Run Tapper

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

# Create a testplan

**Note to early adopters:** 
   These are complex testruns not yet expected to work when executed because they assume OSRC-style automation - but we can experiment with some features already:

* View self documentation of a testplan:
```bash
  $ tapper testplan-new tapper testplan-new --file ~/.tapper/testplans/topic/kernel/generic/test -g
```

* Dryrun the testplan to review its details (for experts): 
```bash
  $ tapper testplan-new tapper testplan-new --file ~/.tapper/testplans/topic/kernel/generic/test -n
```

* Enqueue the testplan (respectively its resulting testruns, which can be many):
```bash
  $ tapper testplan-new tapper testplan-new --file ~/.tapper/testplans/topic/kernel/generic/test
```

**Note to early adopters:** The last command will schedule testruns from the testplan but they will not yet be executed because we have not prepared matching machines yet. But it does not hurt to execute this command.

# View currently scheduled testruns:

```bash
  $ tapper-testrun list --schedule --verbose
```

(To be continued, renormalist needs sleep now...)