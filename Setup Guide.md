**[HOME](Home)** > **[Setup Guide](Setup%20Guide)**

## Dependencies

Flamy requires the program [`dot`](http://www.graphviz.org/) to be able to print table dependency graphs.  
It also requires [`sbt`](http://www.scala-sbt.org/) to compile.

#### Debian-based

```bash
apt-get install graphviz libgraphviz-dev sbt
```

#### Mac OS X

Install brew if not already installed
```bash
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)" < /dev/null 2> /dev/null
```

Install graphviz
```bash
brew install graphviz sbt
```

## Compilation

```
sbt clean stage
```

The packaging directory will be found at `target/universal/stage`,  with the executable at `target/universal/stage/bin/flamy`
and the configuration file at `target/universal/stage/conf/flamy.properties`


### Starting a shell

Once packaged, you can start a shell with 

```
target/universal/stage/bin/flamy shell
```

Once in the shell, the `help` command will list all the available commands and their options, and the `show conf` command
will help you troubleshoot any configuration issue.


### (Optionnal) Running unit tests

```
sbt test
```

### (Optionnal) Granting access for Flamy to the Hive Metastore

Flamy can perform some actions such as metadata retrieval from Hive's Metastore.
It can perform many useful actions such as listing all the schemas, tables, or partitions with useful associated information.

For this Flamy can use either the Thrift client (HiveMetastoreClient) provided by Hive or directly connect to the metastore database via JDBC.
While the first method works out of the box, it is often much slower than the second.
On the other hand, the JDBC connection requires some configuration on the Hive Metastore's side, [as explained here](Setting%20up%20direct%20Metastore%20access).

### (Optionnal) local install :

#### Ubuntu
In your .basrhc, add this and set FLAMY_HOME to the correct value :
```
FLAMY_HOME=<PATH_TO_FLAMY_INSTALL_DIR> 
alias flamy=$FLAMY_HOME/bin/flamy
```

## Next steps

- Try the [demo](Demo)
- Configure flamy by editing `target/universal/stage/conf/flamy.properties` (See the [configuration guide](Configuring%20Flamy))
- Check out [the list of all commands available in Flamy](List%20of%20Commands).




