### **Spark Optimization**

#### **Default Parallelism (`spark.default.parallelism`)**
- This configuration determines the default number of partitions in RDDs when they are created. By default, Spark tries to set the number of partitions equal to the number of cores in your cluster. 
- **Key Points**:
  - This setting is critical when loading data, as Spark uses it to distribute the workload across the available executors.
  - Note that compressed files like ZIPs cannot be split into partitions efficiently, which may reduce parallelism.

#### **Repartition**
- **Definition**: This operation increases or decreases the number of partitions in a dataset.
- **Example**: If you have 10 GB of data, Spark can divide this data equally across 10 executors to process it in parallel.
- **Usage**: You can use `repartition` to change the number of partitions according to your use case (e.g., for better load balancing).
- **Important Details**:
  - **Cost**: Repartition involves a **full shuffle**, which is the costliest operation in Spark. This means data is shuffled across nodes before repartitioning, impacting performance.
  - **When to Use**: Use `repartition` when the number of partitions needs to be changed to ensure better parallelism or balance in workload.
  
#### **Coalesce**
- **Definition**: Coalesce reduces the number of partitions **without a full shuffle**. It tries to merge partitions but keeps the data distribution uneven.
- **Efficiency**: Coalesce is much faster than `repartition` because it doesn’t involve a full shuffle, but it can result in **skewed** (unevenly distributed) partitions.
- **When to Use**: Coalesce is preferred when you want to reduce the number of partitions, particularly after filtering or operations that significantly reduce the data size.

#### **Comparison of Repartition and Coalesce**:
| Operation  | Shuffle Required | When to Use                     | Performance Impact            |
|------------|------------------|----------------------------------|-------------------------------|
| Repartition | Yes              | When increasing or decreasing the number of partitions significantly | High (due to shuffle cost)     |
| Coalesce   | No               | When reducing partitions after filtering or similar operations | Lower (more efficient)         |

---

### **Cache and Persist**

#### **Cache**
- **Definition**: A **caching mechanism** that stores the dataset in-memory across worker nodes, allowing subsequent actions to reuse the data without recalculating transformations.
- **Usage**: Useful when the same dataset will be used multiple times in a sequence of actions.
- **Performance**: Caching avoids recomputation of transformations and thus improves performance in iterative algorithms or multiple actions on the same data.

#### **Persist**
- **Definition**: Persist allows you to store a dataset either in memory, on disk, or a combination of both. It is more flexible than cache because you can choose the storage level.
- **Storage Levels**:
  - `MEMORY_ONLY`: Stores data in memory. If the data doesn’t fit, some of it will not be cached.
  - `MEMORY_AND_DISK`: Stores data in memory and spills excess data to disk.
  - `DISK_ONLY`: Stores data on disk.
  - `MEMORY_ONLY_SER`: Stores data as serialized Java objects in memory (uses less space but more CPU).
  
- **When to Use**:
  - Use `cache()` if you only want in-memory storage, or `persist()` if you need flexibility.
  - Especially useful for iterative algorithms where the same RDD is used in multiple stages.
  
#### **Why Cache/Persist?**
- Without caching or persisting, each action on an RDD triggers **recalculation** of all the transformations that lead to it. By caching/persisting, you save on these computations, improving performance.
- Use cases:
  - When there are multiple **transformations** followed by actions, caching helps avoid redundant computation.
  - When different parts of the data are reused multiple times in different stages, persisting helps optimize.

#### **Metrics**:
- Trade-offs to consider between different storage levels:
  - **Memory Usage**: Higher levels of caching (e.g., `MEMORY_ONLY`) require more memory but offer faster access.
  - **CPU Time**: Lower levels like `DISK_ONLY` require more CPU time since disk access is slower.

---

#### **Additional Tips for Spark Optimization**:
1. **Broadcast Variables**: Use **broadcast variables** to avoid sending large datasets with every task. This helps minimize data transfer across nodes.
2. **Avoiding Skew**: Data skew can impact performance. Use techniques like **salting** to handle skewed data in joins.
3. **Tungsten Execution Engine**: Make sure you're using Spark's **Tungsten engine**, which optimizes memory management and CPU usage, providing better performance for transformations.
