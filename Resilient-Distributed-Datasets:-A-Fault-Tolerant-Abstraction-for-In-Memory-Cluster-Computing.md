# RDD论文

---

####RDD目标
提供一个可以支持applications with work set的抽象(一个可以复用大型并行计算中间结果的应用)。

####RDD编程模型

RDD由对象实现

- transformation指用在这些对象上的方法:
- action 指返回一个值给应用，或者吐数据给存储系统。包括
1. count (返回RDD里的元素个数)
2. collect (返回所有元素)
3. save (输出RDD到存储系统)

RDD以下两方面也可以控制:
- caching (一般存在内存中，内存不够会放到硬盘)
- partitioning (支持hash partition 和 range partition)

![Spark Driver][1]


RDD操作:
![RDD operation.png-129.3kB][2]

####RDD不适用的地方
异步细粒度更新共享状态

####RDD如何实现
- partitions集合
- dependencies(关于parerent RDD)
- metadata(partitioning schema and data placement)

![RDD message.png-25.6kB][3]

####RDD之间的依赖设计

- narrow dependencies (子RDD的分区依赖于父RDD的**分区**)
- wide dependencies  (子RDD每个分区都可以依赖父RDD的**数据**)
![RDD dependencies.png-41.4kB][4]
比较复杂，注意区分[分区依赖还是数据依赖][5]  

这样区分依赖，是为了在窄依赖时方便计算与恢复数据，宽依赖可能要用类似map-reduce的操作了
> 对于两个或两个以上的 RDD 聚合，当且仅当聚合后的 RDD 中 partitioner 类别及 partition 个数与前面的 RDD 都相同，才会与前面的 RDD 构成 1:1 的关系。否则，只能是 ShuffleDependency

####Spark Job Scheduler

> The boundaries of the stages are the shuffle operations required for wide dependencies, or any cached partitions that can short-circuit the computation of a parent RDD.

所以说按照shuffle划分的stage，shuffle是为了实现宽依赖

![RDD stage.png-48.9kB][6]


> For wide dependencies (i.e., shuffle dependencies), we
currently materialize intermediate records on the nodes
holding parent partitions to simplify fault recovery, much
like MapReduce materializes map outputs.
    If a task fails, we re-run it on another node as long
as its stage’s parents are still available. If some stages
have become unavailable (e.g., because an output from
the “map side” of a shuffle was lost), we resubmit tasks
to compute the missing partitions of those stages.


####RDD checkpoint

> checkpointing is useful for RDDs with long lineage graphs composed of wide dependencies

而对于全是窄依赖并且数据来源是稳定存储的RDD,checkpoint是不值得的


  [1]: http://static.zybuluo.com/ZeoJun/q2hogu66lcr6btly7jf1jpvu/spark%20driver.png
  [2]: http://static.zybuluo.com/ZeoJun/2cyybr0gui7h69tutcvb8mb1/RDD%20operation.png
  [3]: http://static.zybuluo.com/ZeoJun/vbd2i9t71se9vrqswe8derhl/RDD%20message.png
  [4]: http://static.zybuluo.com/ZeoJun/6i8yxoz88461ddr7zu9h2k4d/RDD%20dependencies.png
  [5]: https://github.com/JerryLead/SparkInternals/blob/master/markdown/2-JobLogicalPlan.md
  [6]: http://static.zybuluo.com/ZeoJun/nnq580m37n23q72qi3essaa4/RDD%20stage.png