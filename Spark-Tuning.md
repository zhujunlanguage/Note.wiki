#spark tuning 

标签： Spark

---
link 
[advanced-spark-training][1]

####speculation

> - **spark.speculation**	(false)	If set to "true", performs speculative execution of tasks. This means if one or more tasks are running slowly
> in a stage, they will be re-launched.
> - **spark.speculation.interval**	   (100ms)	How often Spark will check for tasks to speculate.
> - **spark.speculation.multiplier**	(1.5)	How many times slower a task is than the median to be considered for speculation.
> - **spark.speculation.quantile**   	(0.75)	Percentage of tasks which must be complete before speculation is enabled for a particular stage.


####codegen
TODO:动态字节码



####gc
> To discover whether GC is the problem:
1. Set spark.executor.extraJavaOptions to include:
“-XX:-PrintGCDetails -XX:+PrintGCTimeStamps”
2. Look at spark/work/app…/[n]/stdout on
executors
3. Short GC times are OK. Long ones are bad.
![gc.png-428kB][2]

使用 `jps` `jstat -gcutils [pid]` `jmap -histo [pid]` `jmap -histo:live [pid]`

使用jstack举例
![example.png-79.5kB][3]

![jstack.png-221.1kB][4]


  [1]: https://databricks-training.s3.amazonaws.com/slides/advanced-spark-training.pdf
  [2]: http://static.zybuluo.com/ZeoJun/1yqx5wvbbmbu43r2q14jl2id/gc.png
  [3]: http://static.zybuluo.com/ZeoJun/i0a7eafnjv5a2ebr2835wt0f/example.png
  [4]: http://static.zybuluo.com/ZeoJun/2vp542six7v1bg7z918k2366/jstack.png