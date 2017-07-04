**[HOME](Home)** > **[Demo](Demo)** > **[Part 1](Demo_1)**

Following [Part 0](Demo) of this tutorial, we will now run a few offline commands.

## Part 1. Local commands 

### Folder architecture

First, let us have a look at what this repository contains

We see a `conf/` folder containing the configuration file for flamy, a `data/` folder that contains sample data, 
and most importantly a `model/` folder that contains your first Hive project using flamy.

If you take a look at the conf, you see that flamy is configured via the `conf/flamy.properties` file,
in which the configuration line `flamy.model.dir.paths = model` indicates to flamy where the model folder is located.

```
$ tree conf
conf
├── flamy.properties
└── log4j2.properties
```

As you can see, the `model/` follows the architecture pattern used by Hive to store data on hdfs: 
`model/schema_name.db/table_name/...`

```
$ tree model
model
├── model_PRESETS.hql
├── nasa
│   ├── facts.db
│   │   └── http_status
│   │       └── CREATE.hql
│   ├── nasa_access.db
│   │   ├── daily_logs
│   │   │   ├── CREATE.hql
│   │   │   └── POPULATE.hql
│   │   ├── daily_url_error_rates
│   │   │   ├── CREATE.hql
│   │   │   └── POPULATE.hql
│   │   ├── daily_urls
│   │   │   ├── CREATE.hql
│   │   │   └── POPULATE.hql
│   │   └── daily_urls_with_error
│   │       ├── CREATE.hql
│   │       └── POPULATE.hql
│   └── nasa_access_import.db
│       ├── daily_logs
│       │   ├── CREATE.hql
│       │   └── POPULATE.hql
│       └── raw_data
│           └── CREATE.hql
└── VARIABLES.properties
```

Each folder contains one or two .hql files called `CREATE.hql` and `POPULATE.hql`.
If you open them, you will see that the CREATEs contain the definition of each table (CREATE TABLE ...)
and the POPULATEs contain INSERT statements to populate the tables with data.

As you can see, we have already written all the Hive queries that need, and we will demonstrate how flamy
can help us leverage that code efficiently and easily.

It's now time to try flamy's first feature: `show graph` !

### show graph

```
flamy> show graph
INFO: Files analyzed: 18    Failures: 0
graphs printed at :
   file:///tmp/flamy-user/result/graph%20.png
   file:///tmp/flamy-user/result/graph%20_light.png
```

Normally, a new window should automatically open and show you these images
(You should be able to see the second one by pressing the right arrow):

<img src="https://github.com/flaminem/flamy-demo/raw/master/images/graph.png" alt="NASA graph light"/> 

If not, you can also try right-clicking or ctrl-clicking on the url (fi<span>le://</span>/.../graph%20.png) displayed by the shell to open the file.

This is one of flamy's main feature: flamy just parsed the whole `model/` folder, found and parsed all the `CREATE.hql` and `POPULATE.hql` files,
and build the dependency graph of the tables. 
Simply put, we have an arrow going from table A to table B if we insert data comming from table A into table B.
This is quite different from ORM design diagrams, where arrows symbolize foreign keys relationship, which do not exist in Hive.

As you can see, flamy always proposes two graphs, one 'light graph' to see the relationship between the tables, and another heavier graph that
also displays the columns and partitions of each table. The big dotted boxes each correspond to a schema.

Of course, for big projects, displaying a whole graph with hundred of tables is not practical, which is why the `show graph` command
take schema or table names as argument, to be able to concentrate on single tables.
For instance, let us type:
```
flamy> show graph nasa_access.daily_logs
INFO: Files analyzed: 18    Failures: 0
graphs printed at :
   file:///tmp/flamy-user/result/graph%20nasa_access.png
   file:///tmp/flamy-user/result/graph%20nasa_access_light.png           
```

This opens a new window with two new graphs, where only the tables insed the schema nasa_access are displayed, 
and where the dependencies that do not belong to nasa_access are still summarized in blue.

This `show graph` feature gives you a whole new way to navigate through your Hive table and better understand the architecture
you or your fellow colleagues have created. 
This is very useful at every stage of the workflow's life: from early design and code review, to troobleshooting and production.

This command has a few options that are very useful to learn to master, you can get the list by typing `help show graph` or `show graph --help`.
The most worth to be mentionned are: 
- '-o --out' : allows you to see the downstream dependencies of a table, very useful when editing or removing a table to see what will be impacted
- '-I --in-defs' : to see the complete definitions of the upstream dependencies
- '-v --skip-views' : to see the tables behind the views

We will now see the next useful feature: `check`

### check

When designing or updating a Hive workflow, making sure everything works can be complicated.
Sometimes, even renaming a column is prohibited as it would cause too much hassle. 
However, keeping a data pipeline clean without ever renaming anything is like 
keeping a java project without ever refactoring: near to impossible.

The first reflex to acquire once you start using flamy is to always use the check command.
In a way, it is like compiling your SQL code.

Let us try it:
```check quick```
[![02_check_quick](https://github.com/flaminem/flamy-demo/raw/master/gifs/02_check_quick.gif)](https://asciinema.org/a/xfBGK1LZ4rJ4Vu8xRm5LkO8N7)
*(you can click the image to get a video with better resolution)*

As you can see, we voluntarily left a typo in one of the POPULATE.hql files.
This one is easy to solve, it is simply a comma that should not be there before the FROM.
You can open the file by right-clicking (MacOS) or ctrl-clicking (Linux) of the file where the typo is, and fix it.

Once the typo is fixed, rerun the `check quick` command to validate that all the queries are ok.
The `check quick` command is able to detect several kind of errors, including
- Syntax errors
- Wrong number of columns
- Unknown column references
- Table name not corresponding to the file path

The validation was made to be as close as possible as Hive's, but there might be some discrespancies,
for instance, flamy will complain if you insert two columns with the same alias into a table while Hive will not. 

Now that the quick check is valid, let us try the long check:
```check long```
[![03_check_long](https://github.com/flaminem/flamy-demo/raw/master/gifs/03_check_long.gif)](https://asciinema.org/a/If488WHAlcgkxlbLEXBESXIeO)
*(you can click the image to get a video with better resolution)*

As you can see, the long check takes longer and found another error.
Basically, what the long check does is performing a quick check first, 
then creating all the tables in an empty build-in environment, and finally 
performing an EXPLAIN statement on every POPULATE.hql with Hive to ensure 
that they are all compiled by Hive.

The error we found this time is a Semantic error: we forgot to add the column file_extension to the GROUP BY statement.
Once you have fixed this error, run `check long` again to make sure all your Hive queries are correct.

This feature is extremely useful, and it is quite easy to use with a Continuous Integration
server to make sure that whenever someone commits a change to the code base, nothing is broken.

Once all our queries are valid, there is only one thing left to do: run them!

### run

Let us run the following command:
```run --dry --from nasa_access.daily_logs --to nasa_access.daily_url_error_rates```
[![04_dry_run](https://github.com/flaminem/flamy-demo/raw/master/gifs/04_dry_run.gif)](https://asciinema.org/a/n2KQG0zd2ZkMBS7PsX2c2WY0e)
*(you can click the image to get a video with better resolution)*

Since we haven't configured flamy for accessing a remote Hive database, the only thing we can
do for now is performing a local dry-run.
The dry-run mode is activated with the "--dry" option, and allows you to check what 
the command you type is going to do without actually running it. 
Any query-compile-time error will be spotted, which means that if the --dry run works, the only
type of error you might encouter when running the command for real will be runtime errors.

The next arguments where a --from and a --to which allows you to ask flamy to run every POPULATE.hql
related to the tables that are located in the graph between the '--from' tables and the '--to' tables.

You can also simply write the name of all the tables you want to run, or the name of a schema if you want
to run the queries for all the tables in that schema.  
For instance, if you run the command `run --dry nasa_access` you will see it has exactly the same behavior.

Flamy runs the query by following the dependency ordering of the tables, and runs them in parallel whenever possible (even if it too fast to see in this example).
The maximal number of queries run by flamy simultaneously is set by `flamy.exec.parallelism` which equals `5` by default.

Finally, as you might have noticed, next to each successful run is a `{DAY -> "1995-08-08"}`, this inform you that
in the corresponding POPULATE, the variable `${DAY}` has been substituted with the value `"1995-08-08"`.
This value is set inside the file `model/VARIABLES.properties`, which is itself given to flamy via the `flamy.variables.path` 
configuration parameter.

You can try changing this value either by editing the `VARIABLES.properties` file, or simply with the `--variables` option, 
as in the following command:
```run --dry --from nasa_access.daily_logs --to nasa_access.daily_url_error_rates```
[![05_dry_run_2](https://github.com/flaminem/flamy-demo/raw/master/gifs/05_dry_run_2.gif)](https://asciinema.org/a/nXt7mzQ9X84x5ioy8477rYAcD)
*(you can click the image to get a video with better resolution)*

Beware that this option should be given before the main `run` command.
Every variable used in a POPULATE should have a default value in the VARIABLES file, to allow flamy performing checks.

Now that you successfully ran your first dry-run, it is time to reach the interesting part: 
running commands against a remote cluster!

## Summary

We have seen how flamy helps us visualizing the dependency graph of the Hive queries that we wrote,
and validating all our queries like a compiler would do. 
Thanks to this, refactoring a Hive worflow, by renaming a table or a column for instance, has never been so easy.  
Finally, we saw how flamy is able to execute the query workflow in dry-run mode: this will help us in the next
part of this tutorial, where we will run queries against a real (sandbox) Hive environment:

## go to [Part 2](Demo%20Part%202)

