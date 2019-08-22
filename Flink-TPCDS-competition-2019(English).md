Competition background

Performance is the eternal goal pursued by database systems. For this reason, people have done a lot of work on software and hardware, and the industry has a mature test standard set TPC-DS to test these optimizations. In recent days, Apache Flink has become a unified computing engine, and has done a lot of optimization and improvement in SQL and batch support, attracting more and more attention; the new Intel® AoTengTM data center-level persistent memory re-re- Defines a traditional architecture with breakthrough performance levels in memory-intensive workloads, virtual machine density, and fast storage capacity. This topic combines Apache Flink and Intel® AoTengTM Data Center Level Persistent Memory (hereafter referred to as DCPMM) to optimize the software system and utilize hardware features to pursue optimal performance of the TPC-DS test set.

Description of the game

The Flink team provides the Flink branch for the competition. The player performs Flink code optimization to improve the efficiency of Flink SQL execution. The organizing committee provides Benchmark tools for the players to test themselves. During the competition phase, the players will finally package the optimized Flink code and submit it through the Tianchi platform. The Tianchi platform will use the same performance assessment tools for evaluation and ranking.

Game requirements
The test data set used in the game is 100G, and the user uses the Benchmark tool to generate it. The random factor group that generates the data set is not disclosed. The game uses SQL query to generate 99 SQL (including variant SQL) for the TPC-DS tool, a total of 103, the organizing committee selected 20 SQL for evaluation. Players can perform SQL optimization, perform Plan operator optimization, engine optimization, scheduling optimization, data transfer optimization, etc., in order to make SQL jobs execute faster. Players have the opportunity to submit assignments three times a day, with 5 code runs per natural day. The organizing committee reserves the right to modify the competition.

Competition process

1. The player pulls the Flink code from the Flink branch for optimization. 2. The player gets the query from the Benchmark tool. 3. The player generates test data through the Benchmark tool, and it is recommended to convert the data into a parquet format for better performance. 4. Locally use the Benchmark tool to evaluate the optimization effect. 5. The player will package the optimized code and submit it to the Tianchi platform.

Detailed description
Engineering structure
A total of two projects, recommended engineering organization:

+--/home
   +--/hadoop
     +--/flink
        +--/flink-dist
        +--/flink-core
        +--...
     +--/flink-community-perf  
        +--/src
        +--/bin
        +--/resource    
The flink project directory is not elaborated. The flink-community-perf project directory structure is as follows:

+--/src +--/main +--/java +--/scala 
+--/bin +--/params.conf +--/runBenchMark.sh +--/runParquetCnnvertTool.sh +--/ Resource +--/tpcds +--/compileTpcds.sh +--/compileTpcdsMac.sh +--/datagen +--/querygen +--/tpc-ds-tool 
+--/tpc-ds-tool-mac

Engineering code:
Flink game use branch: Flink code is to pull branches from the community apache/flink code, and added some features and bug fixes according to the game needs, please all players based on this code to optimize the Benchmark tool: Flink is used to do TPC-DS A performance testing tool that provides a generated data set, generates a test query, and provides a data set from CSV to parquet. The Benchmark tool has TPC-DS full 99 SQL.

Generate datasets and query (1) Compile the latest tpc-ds tools (v2.11.0), command:
Cd flink-community-perf/resource/tpcds sh compileTpcds.sh

Tpc-ds tools does not support Mac systems. Mac users can use the following command. This tool is derived from tpcds-kit and commands:

Cd flink-community-perf/resource/tpcds sh compileTpcdsMac.sh

(2) Specify scaleFactor (GB) and RNGSEED (random seed) to generate test data. By default, the cd flink-community-perf/resource/tpcds/datagen sh generateTpcdsData.sh 1 0 test data set can be appropriately smaller. The data is located under flink-community-perf/resource/tpcds/datagen/data.

(3) Generate query, provide a full amount of 99 queries under flink-community-perf/resource/tpcds/querygen/queries, where SF1 contains two test SQL, SF100 contains a total of 99 SQL

Optimize the FlinK code (1) Pull the Flink code tpcds-master used by the game, command:

Cd /home/hadoop/flink git remote add flink-tpc-ds git@github.com :flink-tpc-ds/flink.git git fetch flink-tpc-ds git checkout tpcds-master

(2) Optimization

It is also the main part of the game, optimizing Flink code and configuration, including but not limited to the following modules: SQL optimization, optimized for a more reasonable SQL execution Plan. Operator optimization optimizes more efficient SQL execution operators. Engine optimization, optimized scheduling, data transfer, and more can make job execution faster.

(3) Package and upload the optimized Flink code and upload the compressed package to Tianchi:

Cd /home/hadoop/flink/flink-target/flink-dist/target/flink-1.9-tpcds-master-bin

---:parquet Sink Source dependency, need to introduce when using parquet ---
Cp ~/.m2/repository/org/apache/parquet/parquet-column/1.8.2/parquet-column-1.8.2.jar ./lib/ 
cp ~/.m2/repository/org/apache/parquet/parquet -hadoop/1.8.2/parquet-hadoop-1.8.2.jar ./lib/ 
cp ~/.m2/repository/org/apache/parquet/parquet-common/1.8.2/parquet-common-1.8.2. Jar ./lib/ 
cp ~/.m2/repository/org/apache/parquet/parquet-encoding/1.8.2/parquet-encoding-1.8.2.jar ./lib/ 
cp ~/.m2/repository/org/ Apache/parquet/parquet-format/2.3.1/parquet-format-2.3.1.jar ./lib/ 
cp ~/.m2/repository/org/codehaus/jackson/jackson-core-asl/1.8.8/jackson -core-asl-1.8.8.jar ./lib/ 
cp ~/.m2/repository/org/codehaus/jackson/jackson-mapper-asl/1.8.8/jackson-mapper-asl-1.8.8.jar . /lib/
Cp ~/.m2/repository/org/apache/flink/flink-shaded-hadoop-2-uber/2.4.1-7.0/flink-shaded-hadoop-2-uber-2.4.1-7.0.jar ./lib /

---:parquet Sink Source dependency, need to introduce when using parquet ---
Tar --exclude=flink-1.9-tpcds-master/opt/ -zcvf flink-1.9-tpcds-master.tar.gz flink-1.9-tpcds-master/ 
upload your flink-1.10-SNAPSHOT.tar.gz to Tanchi

Performance evaluation
Players can test in the local IDE or on the player's own cluster:

5.1 Local Intellij Test: (1) Find the main class:

Src/main/scala/com.alibaba/flink/benchmark/QueryBenchmark

(2) Modify the pom.xml dependency.

<dependency.scope>compile</dependency.scope>

(3) Set the operating parameters:

Run a sql job (such as query1.sql), set the dataset size to 1G, the number of executions to 3, and the test data format to csv. The running parameters are as follows:

--sqlQueries query1.sql --numIters 3 --scaleFactor 1 --dataLocation /home/hadoop/flink-community-perf/resource/tpcds/datagen/data/SF1 --sqlLocation /home/hadoop/flink-community-perf /resource/tpcds/querygen/queries/SF1 --sqlType tpcds --sourceType csv --optimizedPlanCollect true --dumpFileOfOptimizedPlan /tmp/plan/tpcds --operatorMetricCollect false --dumpFileOfPlanWithMetrics /tmp/metrics --analyzeTable false

Intellij screenshot: enter image description here

Run all sql jobs, set the dataset size to 1G, the number of executions to 3, the test data format to parquet, and the running parameters are as follows:

--sqlQueries all --numIters 3 --scaleFactor 1 --dataLocation / home / hadoop / flink-community-perf / resource / tpcds / datagen / data / SF1 --sqlLocation / home / hadoop / flink-community-perf / resource /tpcds/querygen/queries/SF1 
--sqlType tpcds --sourceType parquet --optimizedPlanCollect true --dumpFileOfOptimizedPlan /tmp/plan/tpcds --operatorMetricCollect false --dumpFileOfPlanWithMetrics /tmp/metrics --analyzeTable false

Players can modify according to their needs, where analyzeTable indicates whether to count all data sets before running SQL.

5.2 Cluster operation: (1) The game uses a standalone cluster, the command is as follows:

Cd /home/hadoop/flink/flink-dist/target/flink-1.9-tpcds-master-bin/flink-1.9-tpcds-master/bin sh start-cluster.sh

You can manage jobs at http:localhost:8081, and you can modify the flink configuration file for better performance before pulling up the cluster.

(2) Set the operating parameters:

Cd /home/hadoop/flink-community-perf/bin vim param.conf

The key parameters are:

Flink binaries package directory
Export FLINK_DIR=/home/hadoop/flink/flink-dist/target/flink-1.9-tpcds-master-bin

File directory stores tpc raw data
Export DATA_LOCATION=/home/hadoop/flink-community-perf/resource/tpcds/datagen/data/SF${SF}

Sql queries local directory
Export SQL_LOCATION=/home/hadoop/flink-community-perf/resource/tpcds/querygen/queries/SF${SF}

Flink-perf jar local file
Export JAR_FILE=/home/hadoop/flink-community-perf/target/flink-community-perf-1.0-SNAPSHOT-jar-with-dependencies.jar

(3) Package the modify the dependencies scope in pom.xml for run in cluster.

   <dependency.scope>provided</dependency.scope>
Build the jar

Cd /home/hadoop/flink-community-perf/ mvn assembly:assembly

(4) Submit tpc-ds benchmark operation

Cd /home/hadoop/flink-community-perf/bin

Run a sql, set the dataset size to 10G, the number of executions is 3, and the running parameters are as follows:

Sh runBenchmark.sh query1.sql 3 SF=10

Run all sql, set the dataset size to 100G, the number of executions is 1, the running parameters are as follows:

Sh runBenchmark.sh all 1 SF=100

Players can modify the param.conf file according to their needs, where analyzeTable indicates whether to collect statistics on all data sets before running SQL.

6. Submit the job to the Tianchi platform (1) After the code optimization is completed, the package is submitted to the Tianchi platform, and the packaging command is as follows:

Cd /home/hadoop/flink/flink-target/flink-dist/target/flink-1.9-tpcds-master-bin

---:parquet Sink Source dependency, need to introduce when using parquet ---
Cp ~/.m2/repository/org/apache/parquet/parquet-column/1.8.2/parquet-column-1.8.2.jar ./lib/ 
cp ~/.m2/repository/org/apache/parquet/parquet -hadoop/1.8.2/parquet-hadoop-1.8.2.jar ./lib/ 
cp ~/.m2/repository/org/apache/parquet/parquet-common/1.8.2/parquet-common-1.8.2. Jar ./lib/ 
cp ~/.m2/repository/org/apache/parquet/parquet-encoding/1.8.2/parquet-encoding-1.8.2.jar ./lib/ 
cp ~/.m2/repository/org/ Apache/parquet/parquet-format/2.3.1/parquet-format-2.3.1.jar ./lib/ 
cp ~/.m2/repository/org/codehaus/jackson/jackson-core-asl/1.8.8/jackson -core-asl-1.8.8.jar ./lib/ 
cp ~/.m2/repository/org/codehaus/jackson/jackson-mapper-asl/1.8.8/jackson-mapper-asl-1.8.8.jar . /lib/
Cp ~/.m2/repository/org/apache/flink/flink-shaded-hadoop-2-uber/2.4.1-7.0/flink-shaded-hadoop-2-uber-2.4.1-7.0.jar ./lib /

---:parquet Sink Source dependency, need to introduce when using parquet ---
Tar --exclude=flink-1.9-tpcds-master/opt/ -zcvf flink-1.9-tpcds-master.tar.gz flink-1.9-tpcds-master/ 
upload your flink-1.10-SNAPSHOT.tar.gz to Tanchi

7. The format conversion tool parquet has better performance in reading and querying a large amount of data. Flink also supports this format. The dataset format generated by the tpc-ds tool is csv, and the benchmark provides tools for conversion.

7.1 Local Intellij Conversion: (1) Find the main class:

Src/main/scala/com.alibaba/flink/benchmark/tools/CsvToParquet

(2) Modify pom.xml:

<dependency.scope>compile</dependency.scope>

(3) Set the main class running parameters:

Convert csv data with a data size of 1G into parquet data:

--scaleFactor 1 --sqlType tpcds --dataLocation /home/hadoop/flink-community-perf/resource/tpcds/datagen/data/SF1 --compressionCodec snappy

You can set the parameters according to your needs.

7.2 Cluster Upconversion: (1) Pull up the flink cluster and command:

Cd /home/hadoop/flink/flink-dist/target/flink-1.9-tpcds-master-bin/flink-1.9-tpcds-master/bin sh start-cluster.sh

(2) Setting parameters:

Cd /home/hadoop/flink-community-perf/bin vim param.conf

The key parameters are:

Flink parquet compression type,parquet format has better performance than csv format
Export COMPRESSION_TYPE=snappy

Flink binaries package directory
Export FLINK_DIR=/home/hadoop/flink/flink-dist/target/flink-1.9-tpcds-master-bin

File directory stores tpc raw data
Export DATA_LOCATION=/home/hadoop/flink-community-perf/resource/tpcds/datagen/data/SF${SF}

Flink-perf jar local file
Export JAR_FILE=/home/hadoop/flink-community-perf/target/flink-community-perf-1.0-SNAPSHOT-jar-with-dependencies.jar

(3) package: modify the dependency scope

   <dependency.scope>provided</dependency.scope>
Compile and package

Cd /home/hadoop/flink-community-perf/ mvn assembly:assembly

(4) Submitting assignments

Cd /home/hadoop/flink-community-perf/bin

Perform a format conversion job

Sh runParquetConvertTool.sh SF=10

Stage title and interpretation

Preliminary

In a given non-DCPMM machine environment, the Flink system and operating parameters are optimized, and the given TPC-DS query is executed in the specified order and looped once.

Rematch

Using a machine with DCPMM hardware, the team is required to further explore and implement possible optimization paths based on DCPMM.

Grading mechanism

The final score is assessed by the total time of the time.

Non-timed phase

Generate a data set by rule to put the system into an initial state (state when all relevant loads are not running after all system restarts) Timing evaluation phase begins

The TPC-DS query is executed serially in the given order, and the cycle count end score is the number of seconds required from the start of the timer to the end of the timer.

The data set is generated by the unified tool and stored on the local disk. The data set must not be modified. All queries are TPC-DS standard queries and may not be modified. Do not cache calculation results or intermediate calculation results. Flink Cluster must be deployed in a single-machine multi-process mode. The data transmission between Flink job nodes must use the blocking mode of the local disk instead of the pipeline mode of direct network transmission. You must not launch features or services that benefit better performance outside of the chronograph evaluation phase, such as building indexes and caching data.

Special Note

1. Due to the large number of preliminary contestants, each participating team will be given a limited number of times (specific number of pending) evaluation opportunities, please cherish the use; 2, please be sure to submit the evaluation after the local verification, in addition to the evaluation of the environment caused by the running points failed, The rest of the situation is considered as an opportunity has been used; 3, in addition to environmental factors, can not provide debugging support for specific implementation.

