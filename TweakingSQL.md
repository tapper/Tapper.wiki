# How to tweak the "create table" statements when creating a new database

## Overview

1. dump create table statements as the OR mapper would use them
1. modify them to your needs
1. execute that modified SQL against your database
1. initialize Tapper but skip its table creation

## Step 0 - Preparations

You should have installed all Tapper modules, e.g., by following the [[HelloWorld]] instructions.

## Step 1 - Dumping create statements

```bash
mkdir -p /tmp/my-tweaked-tapper-tables
cd /tmp/my-tweaked-tapper-tables
perl -Ilib -MTapper::Schema::TestrunDB -MTapper::Model=model -e 'model->create_ddl_dir([qw/MySQL SQLite/], undef, "./")'
```

## Step 2 - Modify the create statements

```bash
vi Tapper-Schema-TestrunDB-4.001043-MySQL.sql
# patch manually whatever you consider important
```

## Step 3 - Create DB

```bash
  $ mysql -u root -p
  $ mysql> drop database testrundb;
  $ mysql> create database if not exists testrundb CHARACTER SET utf8 COLLATE utf8_general_ci;
    mysql> grant all on `testrundb`.* to `tapper`@localhost identified by 'verysecret';
    mysql> quit;
```

## Step 4 - Create tables using the modified SQL

```bash
mysql -u tapper -pverysecret testrundb < Tapper-Schema-TestrunDB-4.001043-MySQL.sql
```

