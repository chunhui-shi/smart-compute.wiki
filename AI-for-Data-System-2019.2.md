This is a collection of interesting papers/materials about applying machine learning to database/computation.


## Visionary, Survey

### [Database Meets Deep Learning: Challenges and Opportunities]() (SIGMOD 2016)

>This paper discusses how database technologies benefit deep learning and how deep learning could be applied to database. Other than NLP could be used for query interface, The authors suggest (parametric) query planning could use deep learning to discover the optimal. Also for some special DB applications (knowledge base and crowdsourcing) and DB data type(spatial and temporal) DL could be applicable. The authors discuss these DB tech. could be applied to help deep learning: operation scheduling, e.g. cost model concept in DB, memory management(caching, paging, locality) in standalone case; Parallelism, consistency, Fault tolerance in distributed training case. could be an area where applying deep learning could be helpful.

### [Machine Learning Meets Databases](https://www.researchgate.net/publication/313228628_Machine_Learning_Meets_Databases) (Datenbank-Spektrum 2017)

> This invited paper in a Germany local conference discusses machine learning functionality on database systems, include libraries, extension to SQL language, optimizers to support both linear and relational algebra. As to machine learning FOR database systems, resource/workload prediction, physical design, storage layout, automatic indexing were mentioned.

### [SageDB: A Learned Database System](https://github.com/chunhui-shi/smart-compute/blob/master/paper/SageDB-%20A%20Learned%20Database%20System.pdf) (CIDR 2019)

> SageDB is from google in Jan. 2019 and gained a lot attractions. This visionary paper argues that models can replace core components of database systems include index structures, sort algorithms and even query executor. The highlights of this research are: an RL based scheduling system which uses graph neural network to encode scheduling algorithms; A differentiable cost model modified from Selinger model then combine with other measures - exception and outlier list; With a cumulative distribution function(CDF), which could help sorting algorithm to roughly find the position of one item(bucket), then use regular sort algorithm to handle items in a bucket locally.

## Automatic Database Management Systems

Self managing database is a field that has been studied for very long time. Basically it is to easy the management and tuning of databases.  

### [Self-Driving Database Management Systems](https://github.com/chunhui-shi/smart-compute/blob/master/paper/Self-Driving%20Database%20Management%20Systems.pdf) (CIDR 2017)

> An novel DBMS [Peloton](https://pelotondb.io/) is presented since previous works that could automatically choose best logical/physical design of a database, such as indexes, partitioning schemes, data organization or materialized views, parameters for applications are either done by an external tuning tool or focus on only one problem. In Peloton architecture, by monitoring database system's workload (queries' runtime metrics and logical semantics), the system first classify the workload then train workload forecasting models of RNNs so the system could prepare for workload fluctuations. Then the third component of Peloton, control framework searches for an action could be taken to improve performance using RHCM(receding-horizon control model) which is to search a best action sequence that could minimize the objective function at each time epoch, but it only apply the first action of the sequence, and repeat this process in next epoch.

### [Automatic Database Management System Tuning Through Large-scale Machine Learning](https://github.com/chunhui-shi/smart-compute/blob/master/paper/Automatic%20Database%20Management%20System%20Tuning%20Through%20Large-scale%20Machine%20Learning.pdf) (SIGMOD 2017)

> A DB tuning tool OtterTune is introduced in this paper from CMU. The idea of OtterTune is to maintain a ML model trained by previous tunings, then use the model to select most important knobs and settings, map workload with previous workloads. The implementation is done on MySQL, Postgres, and Vector(OLAP). The homepage of this research project is [here].(https://db.cs.cmu.edu/projects/ottertune/)

## Machine Learning for Query Processing (Planning, optimizing, execution) 

The extreme(ideal) is to use a deep learning model to replace traditional optimizer which could learn from its own history.

### [Towards a Hands-Free Query Optimizer through Deep Learning](https://github.com/chunhui-shi/smart-compute/blob/master/paper/Towards%20a%20Hands-Free%20Query%20Optimizer%20through%20Deep%20Learning.pdf) [CIDR 2019]

> This vision paper discusses possible solutions to two challenges when apply DL technology to optimizer: DRL requires large training data and especially the training requires providing rewards which is usually latency of a query and it is expensive to collect; the query plan search space is so huge that a naive application of DRL could not address many aspects, e.g. join order enumeration, capture physical operator and access path choosing. 
>
>
>This paper reviews [reJOIN](), a DRL based join order enumerator which can help to reduce search space but the cost of training DRL model is huge, e.g. 72 hours of training. This paper suggests using 'learning from demonstration' to solve the training requirements which is to have the model to mimic an "expert" (e..g. current traditional optimizer) and if the model could mimic the expert well it could start to evolve itself by actually working, making decisions and getting feedbacks from actual running. It also suggests one way to improve cost estimation by "Cost Model Bootstrapping" process, the idea was to wait the optimizer model to converge then the cost model could be evolving too by learning from actual latencies. Third idea of this paper is using incremental learning to train the model to be able to perform on different optimization tasks: join order selection, index selection, join operator selection, aggregate operator selection.

### [SkinnerDB: Regret Bounded Query Evaluation via Reinforcement Learning](https://github.com/chunhui-shi/smart-compute/blob/master/paper/SkinnerDB-%20Regret-Bounded%20Query%20Evaluation%20via%20Reinforcement%20Learning.pdf) (VLDB 2018)

>SkinnerDB is a novel DB system which tries to find out which plan is the best by running small piece workload for each candidate plan to find out which plan is the best.

### [Neo: A Learned Query Optimizer](https://github.com/chunhui-shi/smart-compute/blob/master/paper/Neo-%20A%20Learned%20Query%20Optimizer.pdf) [(arxiv.org)](https://arxiv.org/abs/1904.03711)

> Neo is the first end-to-end optimizer in which every components are replaced by learning models: query representation, cost model, plan search strategy, cardinality estimation. The limitations of this work are: it requires a-priori knowledge of all query rewrite rules; operator types are limited to project, select, equi-join, aggregate; and cannot generalized from database to databases since the features are specific to a set of tables.

> The contributions of Neo include representations of queries and plans: Query encoding that represents joins with adjacency matrix of join graph and three ways to represent predicate vector; Plan encoding in which plan tree is represented as a tree of vectors. A deep neural network(value network) of 13 layers that include 3 tree convolution layers is used to approximate the best-possible query latency.

More research focuses on specific challenges to be solved in specific areas

### 1, Join Ordering 

Join ordering could be very critical to query performance. These are the interesting researches:
 
*  [Learning to Optimize Join Queries With Deep Reinforcement Learning](https://github.com/chunhui-shi/smart-compute/blob/master/paper/Learning%20to%20Optimize%20Join%20Queries%20With%20Deep%20Reinforcement%20Learning.pdf) [Sanjay Krishnan, Berkeley, U of Chicago]
 
>It is interesting to know that the implementation described in this paper was applied on 'realistic' systems like Calcite, SparkSQL. It suggested to use reinforcement learning model to score each join, and these scores could be the input to be taken by a regular optimizer as "Parametric Query Optimization". 

*  [Deep Reinforcement Learning for Join Order Enumeration](https://github.com/chunhui-shi/smart-compute/blob/master/paper/Deep%20reinforcement%20learning%20for%20join%20order%20enumeration.pdf) [aiDM 2018]

>This paper uses an vector representation for plan states and define a action sets for each states, then a policy (policy gradient method) will give each action a score. The reinforcement learning will be used to optimizing the policy at each episode.

### 2, Cost Model and Cardinality Estimation

*  [Learned Cardinalities: Estimating Correlated Joins with Deep Learning](https://github.com/chunhui-shi/smart-compute/blob/master/paper/Learning%20to%20Optimize%20Join%20Queries%20With%20Deep%20Reinforcement%20Learning.pdf)(CIDR 2019)

>

*  [Estimating Join Selectivities using Bandwidth-Optimized Kernel Density Models](https://github.com/chunhui-shi/smart-compute/blob/master/paper/Estimating%20Join%20Selectivities%20using%20Bandwidth-Optimized%20Kernel%20Density%20Models.pdf)(VLDB 2017)

>

* [Towards a Learning Optimizer for Shared Clouds](https://github.com/chunhui-shi/smart-compute/blob/master/paper/Towards%20a%20Learning%20Optimizer%20for%20Shared%20Clouds.pdf) (PVLDB 2018)

> This Microsoft paper presents a machine learning approach for estimating intermediate cardinalities. This approach is to estimate cardinality at each point of a query graph by using many small models (instead of one giant model), and incorporate this approach with optimizer in production via offline workload analysis, parallel training, and annotations for future queries.


### 3, Data structure, Data Layout/Format

* [The Case for Learned Index Structures](https://github.com/chunhui-shi/smart-compute/blob/master/paper/The%20Case%20for%20Learned%20Index%20Structures.pdf) (SIGMOD 2018, google)

> This google paper about learned index is the first effort that try to replace a basic database component with learned models. The ideas and results are mentioned in the SageDB paper.

* [The Data Calculator∗ - Data Structure Design and Cost Synthesis from First Principles and Learned Cost Models](https://github.com/chunhui-shi/smart-compute/blob/master/paper/The%20Data%20Calculator%E2%88%97%20-%20Data%20Structure%20Design%20and%20Cost%20Synthesis%20from%20First%20Principles%20and%20Learned%20Cost%20Models.pdf) (SIGMOD 2018, Harvard)

> A set of design primitives is defined for data layout; the computation cost model could be learned to adapt to hardware and data profiles.

### 4, Execution

* [Using Machine Learning to Optimize Parallelism in Big Data Applications](https://github.com/chunhui-shi/smart-compute/blob/master/paper/Using%20Machine%20Learning%20to%20Optimize%20Parallelism%20in%20Big%20Data%20Applications.pdf)(Future Gener. Comput. Syst. 2017)

> To recommend optimal parallelization settings for applications, a model was developed to learn system and applications metrics observed in previous executions, to detect and explain correlations between performance and parallelism. This paper chose regression algorithms like LASSO, Bayesian Ridge, Boosted Tree(best performance in experiments of this paper) as the machine learning approach, etc. instead of Deep Learning. The result is 11% resource saving and after collecting more information from first runs the improvement could be 50% for the case of connected component with 11GB.

* [Database Learning- Toward a Database that Becomes Smarter Every Time](https://github.com/chunhui-shi/smart-compute/blob/master/paper/Database%20Learning-%20Toward%20a%20Database%20that%20Becomes%20Smarter%20Every%20Time.pdf) (SIGMOD 2017)

>

* [Cuttlefish: A Lightweight Primitive for Adaptive Query Processing](https://github.com/chunhui-shi/smart-compute/blob/master/paper/Cuttlefish-%20A%20Lightweight%20Primitive%20for%20Adaptive%20Query%20Processing.pdf) ()

>

## Resource/Workload Prediction & Management, Scheduler

* [Query-basedWorkload Forecasting for Self-Driving Database Management Systems](https://github.com/chunhui-shi/smart-compute/blob/master/paper/Query-based%20Workload%20Forecasting%20for%20Self-Driving%20Database%20Management%20Systems.pdf) (SIGMOD 2018)

> 