Changes for the next release (currently ongoing):

* complete benchmarking sub system, consisting of 
  * key/value schema to describe data points, usually for benchmark results
  * corresponding backend store, scaling to millions of entries
  * dedicated query api to fetch data points by key/values
  * native charting in Web UI (to replace 100% of codespeed and typical gnuplot uses)
  * REST-like data export of those data
* Scale-up to millions of testruns, reports, and data points
  * especially in WebUI
  * dedicated MySQL optimizations
* "host pools"
  * hide many "nameless" machines behind a single machine name
  * define quota how many of such hosts of a pool can run at same time
  * think of a cloud of instances
* command-line interface harmonized
  * less scattered tools 
  * just one single frontend command "tapper"
* REST api to submit tests and testplans
* merged the 2 databases into 1
  * reports framework and automation more tied together
* General refactoring
  * Tapper-autoreport/bash-test-utils - less dependent on Tapper
  * Hacking - raw SQL support for optional performance tweaks
  * more plugin'ification, to separate internal systems
