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

# Run Tapper

## Start Tapper daemons

You need several daemons running, e.g. in several terminals.

* Automation - Master control program

```bash
  $ tapper-mcp
```

* Automation - event queue

```bash
  $ tapper-mcp-messagereceiver
```
