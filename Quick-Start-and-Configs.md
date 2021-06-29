# Quick Start of Cubed
1. Clone this repo.
2. `make run` to build and run Cubed on localhost using default settings (Java 8 and [Maven](https://maven.apache.org/) are needed).

That's it! Finishing the above steps can quickly start a running Cubed web service with default configs. So you can play with the service and have an overview of its features and UI. However at this point it's not fully functional because none of the outside connectivities have been set up. The following sections describe detailed components and configs.

# Components
A fully-functional Cubed requires the following components:  
1. A running Cubed instance (be built using this repo).
2. An [HCatalog](https://cwiki.apache.org/confluence/display/Hive/HCatalog) registered data source or multiple HCatalog registered data sources.
3. [Oozie](https://oozie.apache.org/), the workflow scheduler system.
4. A [Druid](https://druid.apache.org/) cluster.
5. [HDFS](https://hadoop.apache.org/docs/r1.2.1/hdfs_design.html).
6. (Funnel mart only) [Hive-funnel-udf](https://github.com/yahoo/hive-funnel-udf) registered on [Hive](https://hive.apache.org/).
7. (Optional) BI tools that support Druid connections, such as [Superset](https://superset.incubator.apache.org/), [Turnilo](https://github.com/allegro/turnilo), or [Looker](https://looker.com/).
8. (Optional) A [Bullet](https://bullet-db.github.io/) service, used for data mart cardinality estimation.

In this section we only introduce how we can install Cubed. Configurations regarding Hive, Oozie, Druid cluster, BI tools, and Bullet service are introduced in the [Configuration](#configuration) Section.

# Configuration
## Configuration Parameters
Here is a comprehensive list of all the configuration parameters that can be passed via command line.  

| Parameter        | Description           | Example (Default Value)  |
| :-------------: |:-------------:| :-----:|
|`--help`      | Display help message or not. | false |
|`--version`      | The version number you assign.      |   0.0.0 |
|`--user-name` | User name used for managing pipelines. | cubed_user |
|`--schema-files-dir` | Directory of schema files path.      |    src/test/resources/schemas |
|`--db-config-file` | Database configuration file. | src/main/resources/database-configuration.properties |
|`--pipeline-scripts-path` | Local path for the scripts used for starting and stopping a pipeline. | src/main/resources/bin/ |
|`--sketches-hive-jar-path` | Local path for the Sketches Hive jar. | lib/ |
|`--instance-name` | Name of the cubed instance. | cubed |
|`--pipeline-owner` | Pipeline owner name, usually depends on environment (prod, stg, dev). | prod |
|`--hdfs-output-path` | HDFS output path for data. | /projects/cubed |
|`--pipeline-deploy-path` | HDFS Path for Oozie pipeline configurations. | /user/cubed_user/cubed |
|`--trash-dir` | HDFS trash directory. | hdfs:///user/cubed_user/.Trash |
|`--job-tracker-url` | Hadoop job tracker URL. | jobtracker.cubed.com:8080 |
|`--name-node-url` | Hadoop name node URL. | hdfs://namenode.cubed.com:8080 |
|`--hcat-uri` | HCatalog URI. | hcat://hcatalog.cubed.com:8080 |
|`--hcat-principal` | Hcatalog principal. | hcat/hcat.cubed.com@random.com |
|`--oozie-ui-url` | Oozie UI URL. | https://oozie.cubed.com:8080/oozie |
|`--hive-jdbc-url` | Hive JDBC URL. | jdbc:hive2://hive.cubed.com:8080/default |
|`--oozie-url` | Oozie URL. | https://oozie.cubed.com:8080/oozie |
|`--druid-indexer` | Druid indexer host. | cubed-indexer.cubed.com:8080 |
|`--druid-http-proxy` | Druid HTTP proxy used for loading data into Druid. | http://httpproxy.cubed.com:8080 |
|`--turnilo-url` | URL for the Turnilo BI tool (`%s` is used for variable replacement). | http://turnilo.cubed.com:8080/#%s_%s |
|`--superset-url` | URL for the Superset BI tool. | http://superset.cubed.com |
|`--cardinality-cap` | Cardinality cap for Bullet (if enabled). | 50 |
|`--hdfs-servers` | Remote cluster hdfs servers to support. | hdfs://hdfs-servers.cubed.com |
|`--port` | Port the Cubed service is running on. | 9999 |
|`--threads` | Number of threads Cubed uses. | 200 |
|`--template-output-dir` | Datamart and funnelmart template output folder on HDFS. | /tmp |
|`--pipeline-email` | Email to receive Oozie pipeline failures. | this-email-does-not-exist@cubed.com |
|`--queue` | Queue used for Oozie pipelines. | adhoc |
|`--bullet-query-duration` | Bullet query duration in seconds. | 15 |

In order to make sure the datamart and funnelmart pipelines can be launched and run, aside from the parameters mentioned above, here are the additional parameters needed to be specified in the shell scripts under `src/main/resources/bin`:

| Parameter        | Description           |
| :-------------: |:-------------:|
|`$(PATH)`      | The `PATH` environment variable specifying where executables are located. |
|`$(CLASSPATH)`      | The Java `CLASSPATH` environment variable. |
|`$(JAVA_HOME)`      | Java home directory on local server.      |
|`$(HADOOP_HOME)` | Hadoop home directory on local server. |
|`$(HADOOP_CONF_DIR)` | Hadoop configurations directory on local server. |
|`$(HADOOP_COMMON)` | Hadoop common directory on local server. |
|`$(HIVE_HOME)` | Hive home directory on local server. |
|`$(HIVE_JDBC_HOME)` | Hive JDBC home directory on local server. |
|`$(DRUID_COORD)` | Druid coordinator URL.  |
|`$(DEST_FOLDER)` | The destination folder that datamart and funnelmart oozie pipeline definitions stores into.  |
|`$(LOG_PROPERTIES_FILE)` | The location of the log4j properties (usually named as `log4j.properties`) file.  |

## Onboard Your Own Schemas
The `--schema-files-dir` parameter is where you can put your own schema specifications. It's default value is `src/test/resources/schemas` and you can find examples in this folder. Under `--schema-files-dir`, each schema has its own folder. The folder name is used as the schema name in Cubed. Inside the folder, to yaml files are needed, one for the schema and one for the schema specific operational parameters. The schema file name should contain the keyword "schema", and the operational parameter file should contain the keyword "operational".

### A sample schema file
```yaml

---
schemas:
- tables:
    daily_table: "daily_data"
    hourly_partition: "dt=${YEAR}${MONTH}${DAY}${HOUR}"
    daily_partition: "dt=${YEAR}${MONTH}${DAY}"
    hourly_table: "hourly_data"
  fields:
  - name: "timestamp"
    type: "integer"
    id: 1
  - name: "cookie_one"
    type: "string"
    id: 2
  - name: "browser"
    type: "string"
    id: 3
  - name: "geo_info"
    type: "map<string,string>"
    id: 4
    keys:
    - name: "city"
      id: 40001
    - name: "state"
      id: 40002
    - name: "country"
      id: 40003
  - name: "user_logged_in"
    type: "boolean"
    id: 5
  - name: "debug_tag"
    type: "map<string,boolean>"
    id: 6
    keys:
    - name: "is_ok"
      id: 60001
    - name: "is_deleted"
      id: 60002
  - name: "cookie_two"
    type: "string"
    id: 7
  - name: "random_info_one"
    type: "map<string,string>"
    id: 8
  - name: "random_info_two"
    type: "map<string,string>"
    id: 9
  - name: "user_event"
    type: "string"
    id: 10
  - name: "cookie_one_age"
    type: "string"
    id: 11
  - name: "cookie_one_info"
    type: "map<string,string>"
    id: 12
    keys:
    - name: "version"
      id: 12001
    - name: "age"
      id: 12002
  - name: "network_status"
    type: "string"
    id: 13
  - name: "device"
    type: "string"
    id: 14
  - name: "bucket"
    type: "integer"
    id: 15
  - name: "property"
    type: "string"
    id: 16
  - name: "content_id"
    type: "string"
    id: 17
  name: "schema1"
  database: "schema1"
```

Valid types: `boolean`, `string`, `integer`, `float`, `map<string,string>`, `map<string,boolean>`, `map<string, integer>`, `map<string, float>`

If you have a map type column, you can add enumerated keys with the `keys` field.

Within each schema, you must provide a non-duplicate integer ID for each field and key.

### A sample operational parameters file
```yaml
# Bullet APIs URL
bulletUrl: cubed

# Disable bullet validataion
disableBullet: false

# Disable funnel support
disableFunnel: false

# Oozie job type
oozieJobType: "hourly"

# Oozie backfill job type
oozieBackfillJobType: "daily"

# Target table used in funnel queries
funnelTargetTable: "daily_data"

# User id fields
userIdFields: 
  - "cookie_one"
  - "cookie_two"

# Default filters
defaultFilters:
  - id: "user_logged_in"
    operator: "equal"
    value: 1
  - id: "browser"
    operator: "equal"
    value: "browser1"
  - id: "debug_tag"
    operator: "is_null"

# Hql timestamp column attribute
timestampColumnParam: "timestamp"
```