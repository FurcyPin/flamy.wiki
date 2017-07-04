**[HOME](Home)** > **[Configuring Flamy](Configuring%20Flamy)**

You can check your configuration with the command `flamy config [--on ENV]`

This will display all the values that are active in your configuration for the specified environment.


<table>
<colgroup>
  <col span="1" style="width: 90%;">
  <col span="1" style="width: 10%;">
  <col span="1" style="width: 10%;">
  <col span="1" style="width: 10%;">
</colgroup>
<thead>
<tr>
<th>Property Name</th>
<th>Type</th>
<th>Default</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>flamy.run.dir.path</td>
<td>String</td>
<td>/tmp/flamy-user</td>
<td>Set the directory in which all the temporary outputs will be written. By default this is a temporary directory created in /tmp/flamy-$USER.</td>
</tr>
<tr>
<td>flamy.run.dir.cleaning.delay</td>
<td>Int</td>
<td>24</td>
<td>Set the number of hours for which all the run directories older than this time laps will be automatically removed. Automatic removal occurs during each flamy command startup.</td>
</tr>
<tr>
<td>flamy.regen.use.legacy</td>
<td>Boolean</td>
<td>false</td>
<td>Use the old version of the regen</td>
</tr>
<tr>
<td>flamy.io.dynamic.output</td>
<td>Boolean</td>
<td>true</td>
<td>(experimental feature) The run and regen commands will use a dynamic output, instead of a static output. Only work with terminals supporting ANSI escape codes.</td>
</tr>
<tr>
<td>flamy.io.use.hyperlinks</td>
<td>Boolean</td>
<td>true</td>
<td>Every file path that flamy prints will be formatted as a url. In some shells, this allows CTRL+clicking the link to open the file.</td>
</tr>
<tr>
<td>flamy.auto.open.command</td>
<td>String</td>
<td>xdg-open</td>
<td>Some commands like 'show graph' generate a file and  automatically open it. Use this option to specify the command to use when opening the file,or set it to an empty string to disable the automatic opening of the files.</td>
</tr>
<tr>
<td>flamy.auto.open.multi</td>
<td>Boolean</td>
<td>false</td>
<td>In addition with auto.open.command, this boolean flag indicates if multiple files should be open simultaneously</td>
</tr>
<tr>
<td>flamy.projects</td>
<td>List[String]</td>
<td>List()</td>
<td>Comma-separated list of projects. Only necessary if multiple projects are configured.</td>
</tr>
<tr>
<td>flamy.project</td>
<td>Option[String]</td>
<td>(none)</td>
<td>Select the project you want to use here. Only necessary if multiple projects are configured.</td>
</tr>
<tr>
<td>flamy.udf.classpath</td>
<td>Option[String]</td>
<td>(none)</td>
<td>list of jar paths (separated with ':') where flamy will look for the custom Hive UDFs. Don't forget to also add them as CREATE TEMPORARY FUNCTION in the model's presets file.</td>
</tr>
<tr>
<td>flamy.exec.parallelism</td>
<td>Int</td>
<td>5</td>
<td>Controls the maximum number of jobs that flamy is allowed to run simultaneously.</td>
</tr>
<tr>
<td>flamy.verbosity.level</td>
<td>"DEBUG" | "INFO" | "WARN" | "ERROR" | "SILENT"</td>
<td>INFO</td>
<td>Controls the verbosity level of flamy.</td>
</tr>
<tr>
<td>flamy.model.dir.paths</td>
<td>List[String]</td>
<td>(none)</td>
<td>Space-separated list of folder paths where flamy will look for the SQL files of your model.</td>
</tr>
<tr>
<td>flamy.variables.path</td>
<td>Option[String]</td>
<td>(none)</td>
<td>Path to the file where the variables are defined</td>
</tr>
<tr>
<td>flamy.env.MyEnv.hdfs.conf.dir</td>
<td>String</td>
<td>(none)</td>
<td>The directory containing the configuration files for hadoop, like core-site.xml and hdfs-site.xml. If the specified path is relative, it will be expanded from the directory containing the flamy.properties file.</td>
</tr>
<tr>
<td>flamy.env.MyEnv.hive.presets.path</td>
<td>Option[String]</td>
<td>(none)</td>
<td>Path to the .hql presets file for this environment. These presets will be executed before every query run against this environment.</td>
</tr>
<tr>
<td>flamy.env.MyEnv.hive.meta.fetcher.type</td>
<td>"direct" | "client" | "default"</td>
<td>default</td>
<td>The implementation used to retreive metatada from Hive ('client' or 'direct').</td>
</tr>
<tr>
<td>flamy.env.MyEnv.hive.metastore.uri</td>
<td>String</td>
<td>(none)</td>
<td>Thrift URI of the Hive Metastore. Required in client mode of the meta.fetcher.</td>
</tr>
<tr>
<td>flamy.env.MyEnv.hive.metastore.jdbc.uri</td>
<td>String</td>
<td>(none)</td>
<td>JDBC URI of the Hive Metastore database. Required in direct mode of the meta.fetcher.</td>
</tr>
<tr>
<td>flamy.env.MyEnv.hive.metastore.jdbc.user</td>
<td>String</td>
<td>flamy</td>
<td>JDBC user to use when connecting to the Hive Metastore database. Required in direct mode of the meta.fetcher.</td>
</tr>
<tr>
<td>flamy.env.MyEnv.hive.metastore.jdbc.password</td>
<td>String</td>
<td>flamyPassword</td>
<td>JDBC password to use when connecting to the Hive Metastore database. Required in direct mode of the meta.fetcher.</td>
</tr>
<tr>
<td>flamy.env.MyEnv.hive.server.uri</td>
<td>String</td>
<td>(none)</td>
<td>URI of the Hive Server 2</td>
</tr>
<tr>
<td>flamy.env.MyEnv.hive.server.login</td>
<td>String</td>
<td>user</td>
<td>Login used to connect to the Hive Server 2</td>
</tr>
</tbody>
</table>
