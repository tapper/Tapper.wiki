# Overview

1. Build a Tapper from CPAN only

2. Initialize a ~/.tapper/ wit user-config and example subdirs

3. Run the central daemons to collect test reports and query api

4. Run the web gui to view reports

Essentially it's the test result database without automation.

# Install

## Install your own Perl

```bash
$ curl -kL http://install.perlbrew.pl | bash
$ # follow its instruction for the .bashrc file
$ perlbrew install perl-5.16.2
$ perlbrew switch perl-5.16.2
```

## Install Tapper

```bash
$ cpan App::cpanminus
$ cpanm Task::Tapper::Hello::World
```

# Initialize Tapper

```bash
$ tapper init --default
```

# Try Tapper

Follow [Tapper Hello-World instructions](https://github.com/tapper/Tapper-Cmd/blob/master/lib/auto/Tapper/Cmd/Init/hello-world/README.md) from **Start Tapper**
