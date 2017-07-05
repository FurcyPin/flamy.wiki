**[HOME](Home)** > **[Demo](Demo)** > **[Part 2](Demo_2)**

Following [Part 1](Demo%20Part%201) of this tutorial, we will now run a few commands against a local sandbox environment.
This will require some setup from your part, which will be as easy as running a docker container.

## Part 2. Remote commands 

### Installing a sandbox remote environment

#### With docker

If you have docker installed, simply run this command from inside this project's directory (this might require sudo rights) :

```
docker run --rm -e USER=`id -u -n` -e USER_ID=`id -u` -it -v `pwd`/data:/data/hive -p 127.0.0.1:9083:9083 -p 127.0.0.1:4040:4040 -p 127.0.0.1:10000:10000 fpin/docker-hive-spark
```

It will start a docker that will automatically:
- expose a running Metastore on the port 9083
- expose a running Spark ThriftServer (similar to HiveServer2) on port 10000
- expose the Spark GUI to follow job progress on port 4040
- start a beeline terminal

In case the docker won't start correctly, please make sure the specified ports are not already used by a service on your machine.

#### Without docker

If you don't have docker, you can either [install it](https://store.docker.com/search?type=edition&offering=community), 
or if you can't (e.g. you don't have sudo rights on your workstation) or don't want to install docker, 
you can try installing and configuring Hive and Spark by following the instruction 
from the Dockerfile in [this repository](https://github.com/flaminem/docker-hive-spark), 
and running the file `start.sh`.

You might also need to update your `model/VARIABLES.properties` file to have `EXTERNAL_DATA_LOCATION`
point to the absolute location of the `warehouse/` folder.


### diff/push

We now have a remote environment, which we will be able to query using the `--on` option:
```
show tables --on local
```
[![06_show_tables_empty_local](https://github.com/flaminem/flamy-demo/raw/master/gifs/06_show_tables_empty_local.gif)](https://asciinema.org/a/H7uC2siZNiXhtjwC3V3bd3xBE)
*(you can click the image to get a video with better resolution)*

As you can see, this new environment is empty for now.

We can use the `push` command to create all the schemas on the local environment:
```
show schemas --on local
push schemas --on local
```
[![07_push_schemas](https://github.com/flaminem/flamy-demo/raw/master/gifs/07_push_schemas.gif)](https://asciinema.org/a/hRaU1Z9p7RlEvXL76ioMAgMAG)
*(you can click the image to get a video with better resolution)*

`push` can be used to create schemas and tables on the remote environment.
It will only create schemas and tables that do not already exists.
You can also use the `diff` commands to see the difference between your model and the remote environment.
Of course, you can specify the name of the schemas or tables that you want to interact with.

Let us push the tables on the local environment :
```
diff tables --on local
push tables --on local nasa_access_import facts.http_status
diff tables --on local
push tables --on local
diff tables --on local
```
[![08_push_tables](https://github.com/flaminem/flamy-demo/raw/master/gifs/08_push_tables.gif)](https://asciinema.org/a/wWDCUPxZLesQuGqM2tSR3dkcA)
*(you can click the image to get a video with better resolution)*

As you can see, the first `push` command uses arguments and will only push the table `facts.http_status` and all the
tables in `nasa_access_import`. The second `push`, without argument, will push all the remaining tables.

### describe/repair

Now that the tables are created, we can fetch some information about them.
```
describe tables --on local
```
[![11_describe_tables](https://github.com/flaminem/flamy-demo/raw/master/gifs/11_describe_tables.gif)](https://asciinema.org/a/8i2TOOjFV8LElVq1qKViG6lyd)
*(you can click the image to get a video with better resolution)*

As you can see, the two input tables `facts.http_status` and `nasa_access_import.raw_data` are TEXTFILE,
but the latter doesn't seem to contain any data yet.

If you are familiar with Hive, you know that this is because the partition metadata have to be created first.
We can do this with the `repair` command, that will run the command `MSCK REPAIR TABLE` on the required table.
We can also use the command `describe partitions` to check that the partitions are now created.

```
describe partitions --on local nasa_access_import.raw_data
repair tables --on local nasa_access_import.raw_data 
describe partitions --on local nasa_access_import.raw_data
```
[![09_repair_tables](https://github.com/flaminem/flamy-demo/raw/master/gifs/09_repair_tables.gif)](https://asciinema.org/a/bXyhqjUsflREnQ4VafvDkTOUq)
*(you can click the image to get a video with better resolution)*

As you can see, once the `repair tables` command has run, two new partitions have been added to the table `nasa_access_import.raw_data`

### run (again!)


Let us now run our first real Hive queries with flamy:
```
run --on local nasa_access_import.daily_logs
```

This query shall will take a few minutes, while this run we will take a quick look at our pipeline.

The goal here was to create a simple data pipeline, taking 2 months of gzip raw web server logs, and turning them
into SQL tables where we could monitor the error rates per url and per day for this server. 

Let us look at the graph again:

<img src="https://github.com/flaminem/flamy-demo/raw/master/images/graph%20.png" alt="NASA graph light" width="300"/> 

As you can see, the first table `nasa_access_import.raw_data` is partitioned by month to ingest the two gzipped raw files,
while the rest of the tables are partitioned by day. For this reason the POPULATE action for `nasa_access_import.daily_logs`
take a while because we must parse the whole 2 months of data.
The next queries that we will run will apply to one day at a time, so they won't take as long.


Once the previous query is done, we can now run our queries for the rest of the pipeline,
and check that the new partitions have been created:

```
run --on local nasa_access
describe partitions --on local nasa_access
--variables "DAY='1995-08-09'" run --on local nasa_access
describe partitions --on local nasa_access
```
[![10_run](https://github.com/flaminem/flamy-demo/raw/master/gifs/10_run.gif)](https://asciinema.org/a/qel0wqJ5t4drKsU9JS1ymajXZ)
*(you can click the image to get a video with better resolution)*

Once we have done that, in a real use case, the only thing to do left would be to schedule a job to
run the command `flamy --variables "DAY='$(date +%F)'" run nasa_access` every day (sort of).

The `--dry` option is really useful for testing everything quickly when deploying a new workflow.

Here at Flaminem, we use our own home-made python scheduler, for which we developped a few plugins 
to have a good integration with flamy, and we encourage the community to try using it with their own schedulers.

Thanks to Flamy, we managed to develop, deploy and maintain tens of Hive+Spark workflows, 
running in production hundreds of Hive queries every day, with a very small team of 3 developpers dedicated to it.

We also developped a command called `regen`, that allows flamy to determine by itself when some 
partitions are outdated compared to their upstream dependencies. 
You can learn more about it here.

## What's next ?

Congratulations, you have completed this tutorial and are now free to try flamy for yourself.
From here, you can :

- Try writing new queries on this example, run and validate them with flamy
- Try to plug flamy to your own Hive cluster (see the Configuration page)
- Go to the [FAQ + Did You Know?](FAQ) section to learn a few more tricks
- Check out [Flamy's regen](Regen) section to learn about Flamy's most amazing feature
- Spread the word and star flamy's repo :-)


