**[HOME](Home)** > **[Configuring Flamy](Configuring%20Flamy)**

You can check your configuration with the command `flamy config [--on ENV]`

This will display all the values that are active in your configuration for the specified environment.


| Property Name | Type | Default | Description | 
| ------------- | ---- | ------- | ----------- | 
| flamy.run.dir.path | String | /tmp/flamy-user | Set the directory in which all the temporary outputs will be written. By default this is a temporary directory created in /tmp/flamy-$USER. |
| flamy.run.dir.cleaning.delay | Int | 24 | Set the number of hours for which all the run directories older than this time laps will be automatically removed. Automatic removal occurs during each flamy command startup. |
| flamy.regen.use.legacy | Boolean | false | Use the old version of the regen |
| flamy.io.dynamic.output | Boolean | true | (experimental feature) The run and regen commands will use a dynamic output, instead of a static output. Only work with terminals supporting ANSI escape codes. |
| flamy.io.use.hyperlinks | Boolean | true | Every file path that flamy prints will be formatted as a url. In some shells, this allows CTRL+clicking the link to open the file. |
| flamy.auto.open.command | String | xdg-open | Some commands like 'show graph' generate a file and  automatically open it. Use this option to specify the command to use when opening the file,or set it to an empty string to disable the automatic opening of the files. |
| flamy.auto.open.multi | Boolean | false | In addition with auto.open.command, this boolean flag indicates if multiple files should be open simultaneously |
| flamy.projects | List[String] | List() | Comma-separated list of projects. Only necessary if multiple projects are configured. |
| flamy.project | Option[String] | (none) | Select the project you want to use here. Only necessary if multiple projects are configured. |
| flamy.udf.classpath | Option[String] | (none) | list of jar paths (separated with ':') where flamy will look for the custom Hive UDFs. Don't forget to also add them as CREATE TEMPORARY FUNCTION in the model's presets file. |
| flamy.exec.parallelism | Int | 5 | Controls the maximum number of jobs that flamy is allowed to run simultaneously. |
| flamy.verbosity.level | "DEBUG" \| "INFO" \| "WARN" \| "ERROR" \| "SILENT" | INFO | Controls the verbosity level of flamy. |
| flamy.model.dir.paths | List[String] | (none) | Space-separated list of folder paths where flamy will look for the SQL files of your model. |
| flamy.variables.path | Option[String] | (none) | Path to the file where the variables are defined |
| flamy.env.MyEnv.hdfs.conf.dir | String | (none) | The directory containing the configuration files for hadoop, like core-site.xml and hdfs-site.xml. If the specified path is relative, it will be expanded from the directory containing the flamy.properties file. |
| flamy.env.MyEnv.hive.presets.path | Option[String] | (none) | Path to the .hql presets file for this environment. These presets will be executed before every query run against this environment. |
| flamy.env.MyEnv.hive.meta.fetcher.type | "direct" \| "client" \| "default" | default | The implementation used to retreive metatada from Hive ('client' or 'direct'). |
| flamy.env.MyEnv.hive.metastore.uri | String | (none) | Thrift URI of the Hive Metastore. Required in client mode of the meta.fetcher. |
| flamy.env.MyEnv.hive.metastore.jdbc.uri | String | (none) | JDBC URI of the Hive Metastore database. Required in direct mode of the meta.fetcher. |
| flamy.env.MyEnv.hive.metastore.jdbc.user | String | flamy | JDBC user to use when connecting to the Hive Metastore database. Required in direct mode of the meta.fetcher. |
| flamy.env.MyEnv.hive.metastore.jdbc.password | String | flamyPassword | JDBC password to use when connecting to the Hive Metastore database. Required in direct mode of the meta.fetcher. |
| flamy.env.MyEnv.hive.server.uri | String | (none) | URI of the Hive Server 2 |
| flamy.env.MyEnv.hive.server.login | String | user | Login used to connect to the Hive Server 2 |




