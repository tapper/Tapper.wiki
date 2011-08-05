# Developing on Tapper

## Follow all Tapper github repositories

If you want to checkout the many Tapper libraries from
github you can use [GitMeta](http://search.cpan.org/~mschilli/GitMeta/lib/GitMeta.pm).

First install GitMeta from CPAN. Then to checkout all Tapper repos 
into a subdir "local/projects/Tapper/src/" you can do:

```bash
gitmeta-update git://github.com/amd/Tapper devel/tapper-github.gmf ~/local/projects/Tapper/src/
```

GitMeta, however, will only __fetch__ remote branches. 
To merge them locally you still need to do that explicitely.
