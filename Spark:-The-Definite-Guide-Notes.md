Chapter 4 Notes:
**DataFrame vs DataSets**

Dataframes are untyped where as Datasets are typed. 
* DataFrames also check the data against the its schema but the checks are done during run time.
* Datasets check the data against its schema during compile time only. Due to this, datasets are enabled/supported on Java virtual machine(JVM) languages - scala or java and we specify types using case types or java bean classes.

For Spark(in scala), dataframes are nothing but datasets of type 'Row'.
The 'Row' type is spark's internal representation of its optimized in memory format which is of high performance for data computation.
This format makes for highly specialized and efficient computation because rather than using JVM types, which can cause high garbage-collection and object instantiation costs, Spark can operate on its own internal format without incurring any of those costs.

For spark(in pyspark or R), everything is a dataframe so we always operate in optimized format.

### Spark's structured api execution:
Below mentioned are the steps followed during execution
1. Write Dataframe/SQL code
2. Submit code to spark via command line or spark-submit
3. Spark converts the code into logical plan 
4. Logical plan is then converted to physical plan by including optimisations along the way.
5. Spark executes the physical plan and returns the result.

Logical Planning:
The first phase of execution is meant to take user code and convert it into a logical plan
The logical plan only represents a set of abstract transformations that do not refer to executors or drivers, it’s purely to convert the user’s set of expressions into the most optimized version. It does this by converting user code into an unresolved logical plan. This plan is unresolved because although your code might be valid, the tables or columns that it refers to might or might not exist. Spark uses the catalog, a repository of all table and DataFrame information, to resolve columns and tables in the analyzer. The analyzer might reject the unresolved logical plan if the required table or column name does not exist in the catalog. If the analyzer can resolve it, the result is passed through the Catalyst Optimizer, a collection of rules that attempt to optimize the logical plan by pushing down predicates or selections. Packages can extend the Catalyst to include their own rules for domain-specific optimizations.

Physical planning:
After successfully creating an optimized logical plan, Spark then begins the physical planning process. The physical plan, often called a Spark plan, specifies how the logical plan will execute on the cluster by generating different physical execution strategies and comparing them through a cost model.After successfully creating an optimized logical plan, Spark then begins the physical planning process. The physical plan, often called a Spark plan, specifies how the logical plan will execute on the cluster by generating different physical execution strategies and comparing them through a cost model.

Finally the RDD's and transformations are performed and the results are returned.