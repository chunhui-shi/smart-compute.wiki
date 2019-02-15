There are many interesting research papers about how to apply deep learning to database. And these papers can be categorized to several topics:

# Optimizer 

The extreme(ideal) is to use a deep learning model to replace traditional optimizer which could learn from its own history.

### [Towards a Hands-Free Query Optimizer through Deep Learning](https://github.com/chunhui-shi/smart-compute/blob/master/paper/Towards%20a%20Hands-Free%20Query%20Optimizer%20through%20Deep%20Learning.pdf) [CIDR 2019]


More researches focuses some challenges to be solved in specific areas

## 1, Join Ordering 

Join ordering could be very critical to query performance. These are the interesting researches:
 
### [Learning to Optimize Join Queries With Deep Reinforcement Learning](https://github.com/chunhui-shi/smart-compute/blob/master/paper/Learning%20to%20Optimize%20Join%20Queries%20With%20Deep%20Reinforcement%20Learning.pdf) [Sanjay Krishnan, Berkeley, U of Chicago]
 
This paper suggested to use reinforcement learning model to score each join, and these scores could be the input to be taken by a regular optimizer as "Parametric Query Optimization". The implementation was applied to Calcite, SparkSQL.

### [Deep Reinforcement Learning for Join Order Enumeration](https://github.com/chunhui-shi/smart-compute/blob/master/paper/Deep%20reinforcement%20learning%20for%20join%20order%20enumeration.pdf) [aiDM 2018]

This paper uses an vector representation for plan states and define a action sets for each states, then a policy (policy gradient method) will give each action a score. The reinforcement learning will be used to optimizing the policy at each episode.

## 2, Cost Model

## 3, Cardinality Estimation

###
## 4, Index Selection or Creation On-fly

## 5, Data Layout/Format

## 6, As the 