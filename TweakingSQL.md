# How to tweak the "create table" statements when creating a new database

## Overview

1. dump create table statements as DBIx::Class (the Object-Relational-Mapper library) would use them
1. modify thoat SQL dump to your needs
1. execute that modified SQL against your database
1. initialize Tapper with ```tapper init --default``` but skip its table creation part for the ```testrundb```

## Step 0 - Preparations

You should have installed all Tapper modules, e.g., by following the [[HelloWorld]] instructions.

## Step 1 - Dump the "create tables" SQL

```bash
mkdir -p /tmp/my-tweaked-tapper-tables
cd /tmp/my-tweaked-tapper-tables
perl -MTapper::Schema::TestrunDB -MTapper::Model=model -e 'model->create_ddl_dir([qw/MySQL SQLite/], undef, "./")'
```

## Step 2 - Modify the create statements

```bash
vi Tapper-Schema-TestrunDB-4.001043-MySQL.sql
# patch manually whatever you consider important
```

Remember that the relational structure, constraints, etc. should still match the schema as defined in [[Tapper::Schema::TestrunDB | https://metacpan.org/release/Tapper-Schema]].

## Step 3 - Create DB

```bash
  $ mysql -u root -p
  $ mysql> drop database testrundb;
  $ mysql> create database if not exists testrundb;
    mysql> grant all on `testrundb`.* to `tapper`@localhost identified by 'verysecret';
    mysql> quit;
```

Modify these statements to your needs, e.g., for using UTF-8.

## Step 4 - Create tables using the modified SQL

```bash
mysql -u tapper -pverysecret testrundb < Tapper-Schema-TestrunDB-4.001043-MySQL.sql
```

